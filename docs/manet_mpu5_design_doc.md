# MANET MPU5 Clone - High Level Design Document

## 1. Executive Summary

This document outlines the design for **MeshHawk**, an open-source Mobile Ad-Hoc Network (MANET) radio system that provides MPU5-class functionality using the Raspberry Pi Compute Module 5 (CM5) as the core processing unit. MeshHawk delivers tactical networking capabilities with integrated SIGINT functions, video integration, and dual-net communications for operations in environments where traditional infrastructure is unavailable or compromised.

## 2. Project Overview

### 2.1 Objectives
- Create an open-source alternative to proprietary MPU5 MANET solutions
- Leverage commercial off-the-shelf (COTS) components for cost-effectiveness
- Provide secure, resilient mesh networking with SIGINT capabilities
- Enable rapid deployment and easy maintenance with modular components
- Support multiple communication protocols, video integration, and ATAK compatibility

### 2.2 Key Requirements
- **Performance**: Support for 50+ concurrent nodes in mesh network
- **Range**: 5-15km line-of-sight depending on RF front-end configuration
- **Power**: Modular battery system supporting 12-24 hour operations
- **Environmental**: Ruggedized design for tactical deployment
- **Security**: AES-256 encryption, secure key management via TPM
- **Latency**: <50ms for tactical voice communications
- **Video**: SDI input for helmet cameras and external video sources
- **ATAK Integration**: Full Android Team Awareness Kit support

## 3. System Architecture

### 3.1 Hardware Architecture

#### Core Processing Unit
- **Primary**: Raspberry Pi Compute Module 5
  - ARM Cortex-A76 quad-core processor
  - 8GB LPDDR5 RAM
  - PCIe 2.0 x1 interface dedicated to SSD storage
  - Multiple USB 3.0 ports for SDR interfaces

#### Radio Subsystem
- **Primary MANET Radio**: LimeSDR-USB
  - 2x2 MIMO (2 TX, 2 RX channels)
  - 100kHz - 3.8GHz frequency coverage
  - Up to 61.44 MS/s sample rate
  - Connected via USB 3.0
- **ADSB Receiver**: RTL-SDR dongle dedicated to ADS-B monitoring
- **SIGINT Receivers**: 2x RTL-SDR dongles for user-configurable monitoring
- **Meshtastic Backup**: RAK4630 module (nRF52840 + SX1262)
  - Independent LoRa network for fallback communications
  - Operates autonomously from main system

#### Swappable RF Front-End System
- **Modular Design**: Hot-swappable RF modules (system powered down)
- **Self-Identification**: EEPROM-based module identification
- **Power Levels**: Fixed power modules (1W, 10W, 25W, 50W variants)
- **Band Coverage**:
  - VHF Low: 30-88 MHz
  - VHF High: 136-174 MHz  
  - UHF: 400-470 MHz
  - 700-800 MHz (Public Safety)
  - L-band: 1-2 GHz
  - S-band: 2-4 GHz
- **Connections**: Separate RF output (SMA/N-type) and control interface (SPI + power)

#### Navigation System
- **GNSS Module**: Multi-constellation receiver
  - GPS, GLONASS, Galileo, BeiDou support
  - Enhanced acquisition in challenging environments
  - Integrated with ATAK for positioning and blue force tracking

#### Security Module
- **TPM 2.0 Chip**: Discrete TPM for secure key storage
- **Key Management**: USB-based key loading system
  - Keys encrypted with radio's public key
  - Unique per-radio encryption keys
  - Certificate-based trust model with signing authority

#### Carrier Board Design
- **Form Factor**: Custom PCB matching MPU5 dimensions and mounting
- **Storage**: M.2 NVMe SSD via PCIe 2.0 x1
- **Interfaces**:
  - 2x Gigabit Ethernet (PoE+ capable)
  - 4x USB 3.0 (for SDRs and peripherals)
  - RS-232/485 serial
  - SDI video input connector
  - NATO spec headset connector
  - Milspec connector for chest display
  - GPIO expansion header
- **Power Management**: 
  - Multi-rail DC-DC converters
  - Supercapacitor backup for battery hot-swap
  - Battery communication via I2C

### 3.2 Modular Battery System

#### Battery Pack Design
- **Configuration**: 16x 18650 cells (3400mAh each) in 4S4P arrangement
- **Capacity**: ~54Ah at nominal 14.8V (800Wh total)
- **Stackable Design**: Identical bayonet mounts on top and bottom
- **Smart BMS**: Integrated battery management with microcontroller
- **Communication**: I2C bus with unique serial number identification
- **Weight**: ~1kg per pack including BMS and enclosure

#### Power Management
- **Smart Switching**: Bottom-to-top drain sequence
- **Hot-Swap Capability**: Supercapacitor backup during battery changes
- **Stack Discovery**: Top-down relay enumeration at startup
- **Individual Monitoring**: Per-pack SOC, health, temperature, cycle count
- **Emergency Mode**: Automatic TX disable during battery swap

### 3.3 User Interface System

#### Chest Display Unit
- **Screen**: 7" touchscreen display
- **Connection**: Wired via milspec connector and custom tactical cable
- **Power**: Fed from main unit battery via cable
- **Functions**: Full ATAK interface, radio control, system status
- **Modular Design**: Replaceable without major system changes

#### Tactical Headset Interface
- **Connector**: NATO standard headset connector
- **Audio**: Full-duplex audio with noise cancellation support
- **Controls**:
  - Dual PTT buttons (squad net / command net)
  - Infinite rotation detent encoder for channel selection
  - 4-8 channels per net (software configurable)
- **Channel Management**: All channel assignments configured in radio software

### 3.4 Software Architecture

#### Operating System
- **Base OS**: Custom Linux distribution optimized for tactical use
- **Real-time Kernel**: RT patches for time-critical operations
- **Container Runtime**: Docker for application isolation
- **ATAK Integration**: Android Team Awareness Kit running in Waydroid

#### MANET Protocol Stack
```
┌─────────────────────────────────────────┐
│     ATAK (Android in Waydroid)          │
├─────────────────────────────────────────┤
│           Applications Layer            │
├─────────────────────────────────────────┤
│        Routing & QoS Management         │
├─────────────────────────────────────────┤
│         Network Layer (IPv4/IPv6)       │
├─────────────────────────────────────────┤
│        MAC Layer (TDMA/CSMA-CA)         │
├─────────────────────────────────────────┤
│      Physical Layer (LimeSDR-USB)       │
└─────────────────────────────────────────┘
```

#### Key Software Components
- **MANET Routing**: OLSR (Optimized Link State Routing) or AODV
- **SDR Framework**: GNU Radio with LimeSuite integration
- **Message Fallback**: Automatic routing to Meshtastic for simple messages
- **Video Processing**: SDI input processing and mesh distribution
- **Security**: IPSec, WPA3, TPM-based certificate management
- **Voice/Video**: RTP/RTCP stack with codec support (G.711, G.729, H.264)
- **Battery Management**: I2C-based pack monitoring and control

## 4. Detailed Component Specifications

### 4.1 Radio Frequency Design
- **Primary MANET**:
  - LimeSDR-USB providing clean drive signals to RF front-ends
  - Software-defined modulation (OFDM, PSK, FSK)
  - Power amplification handled entirely in swappable front-ends
- **SIGINT Capabilities**:
  - Dedicated ADS-B monitoring (1090MHz)
  - 2x configurable RTL-SDR receivers for signal intelligence
  - Frequency coverage: 24MHz - 1.7GHz per RTL-SDR
- **Backup Communications**:
  - RAK4630 Meshtastic module for LoRa mesh backup
  - Independent operation from main system

### 4.2 Network Protocols
- **Primary Mesh**: High-speed tactical data networking
- **Backup Mesh**: Meshtastic LoRa for text message fallback
- **Dual-Net Architecture**: Separate squad and command channels
- **QoS**: Traffic prioritization for voice, video, and data
- **Multicast**: Support for group communications and video distribution

### 4.3 Security Features
- **Hardware Security**: TPM 2.0 for secure key storage
- **Key Distribution**: USB-based loading with per-radio encryption
- **Network Security**: AES-256 encryption, certificate-based authentication
- **Access Control**: Individual radio banning capability via key revocation

### 4.4 Video Integration
- **Input**: Professional SDI connector for helmet cameras
- **Processing**: Real-time encoding for mesh distribution
- **Integration**: Full ATAK integration for situational awareness
- **Bandwidth Management**: Adaptive quality based on network conditions

## 5. Physical Design

### 5.1 Mechanical Specifications
- **Main Unit**: MPU5-compatible form factor and mounting
- **Dimensions**: Matching original MPU5 large radio configuration
- **Weight**: ~2.5kg including single battery pack
- **Construction**: DIY aluminum/magnesium enclosure design
- **Mounting**: Standard equipment rack and tactical mounting options

### 5.2 Environmental Specifications
- **Operating Temperature**: -20°C to +60°C
- **Storage Temperature**: -40°C to +85°C
- **Humidity**: 0-95% non-condensing
- **Shock/Vibration**: MIL-STD-810G compliance
- **Ingress Protection**: IP65 rating for tactical environments

### 5.3 Power System
- **Battery Chemistry**: Li-ion 18650 cells
- **Configuration**: 16 cells per pack (4S4P arrangement)
- **Voltage**: 12-16.8V operating range
- **Runtime**: 12-24 hours depending on configuration and usage
- **Hot-Swap**: Supercapacitor-backed seamless battery replacement
- **Charging**: External smart charger for battery packs

## 6. Software Development Plan

### 6.1 Development Phases
1. **Phase 1**: Linux bring-up, basic SDR integration, hardware interfaces
2. **Phase 2**: MANET protocol implementation and basic networking
3. **Phase 3**: ATAK integration, video processing, user interfaces
4. **Phase 4**: Security implementation, key management, TPM integration
5. **Phase 5**: SIGINT functions, Meshtastic integration, fallback systems
6. **Phase 6**: Field testing, optimization, and production preparation

### 6.2 Open Source Strategy
- **License**: GPL v3 for core networking, MIT for utilities and hardware designs
- **Repository**: GitHub with comprehensive documentation and CAD files
- **Community**: Developer forums, regular releases, contribution guidelines
- **Hardware**: Open hardware designs for enclosures and carrier boards

## 7. Performance Specifications

### 7.1 Network Performance
- **Throughput**: Up to 30 Mbps aggregate (depending on RF front-end)
- **Latency**: <50ms voice, <200ms data
- **Network Capacity**: 50+ nodes per mesh subnet
- **Range**: 5-50km depending on RF front-end and terrain
- **Video**: Real-time SDI input distribution across mesh

### 7.2 SIGINT Performance
- **ADS-B**: Full 1090MHz monitoring and decoding
- **Configurable Monitoring**: 24MHz - 1.7GHz coverage per RTL-SDR
- **Processing**: Real-time signal analysis and logging
- **Integration**: SIGINT data available to ATAK applications

### 7.3 Reliability
- **MTBF**: >8760 hours (1 year) continuous operation
- **Availability**: >99.5% uptime with proper maintenance
- **Failover**: <5 second route reconvergence, automatic Meshtastic fallback
- **Battery Management**: Individual pack monitoring and replacement

## 8. Manufacturing and Cost Analysis

### 8.1 Bill of Materials (Estimated)
- Raspberry Pi CM5: $95
- LimeSDR-USB: $350
- 3x RTL-SDR dongles: $90
- RAK4630 module: $25
- TPM 2.0 chip: $15
- Custom carrier board: $200
- Multi-constellation GNSS: $50
- 7" display assembly: $100
- Battery pack (16x 18650 + BMS): $150
- RF front-end module: $100-300 (depending on power level)
- Enclosures and mechanical: $120
- Connectors and cables: $80
- **Total System Cost**: ~$1,375-1,575 (excluding development costs)

### 8.2 Manufacturing Strategy
- Open hardware design enables distributed manufacturing
- Initial production via contract manufacturers
- Modular design allows for third-party component development
- Component sourcing optimized for availability and cost

## 9. Testing and Validation

### 9.1 Comprehensive Test Plan
- **Unit Testing**: Individual component validation and integration
- **Network Testing**: Multi-node mesh validation up to 50+ nodes
- **Environmental Testing**: Temperature, humidity, shock, and vibration
- **EMC Testing**: RF emissions and susceptibility validation
- **Security Testing**: Penetration testing and key management validation
- **Field Testing**: Real-world tactical scenario validation
- **Video Testing**: SDI input processing and mesh distribution
- **SIGINT Testing**: Signal monitoring and analysis validation

### 9.2 Compliance and Certification
- **RF Emissions**: FCC Part 15/97 compliance for all frequency bands
- **Safety Standards**: CE marking and relevant safety certifications
- **Military Standards**: Selected MIL-STD compliance where applicable
- **Open Source Compliance**: License compatibility and attribution

## 10. Risk Assessment and Mitigation

### 10.1 Technical Risks
- **SDR Integration Complexity**
  - *Mitigation*: Proven GNU Radio framework, extensive LimeSDR community
- **RF Front-end Development**
  - *Mitigation*: Staged approach starting with commercial amplifier modules
- **Power Management Complexity**
  - *Mitigation*: Conservative thermal design, extensive testing
- **Software Integration**
  - *Mitigation*: Modular architecture, containerized applications

### 10.2 Supply Chain Risks
- **Component Availability**
  - *Mitigation*: Multiple vendor options, inventory management
- **Semiconductor Shortages**
  - *Mitigation*: Early procurement, alternative component identification
- **Custom Manufacturing**
  - *Mitigation*: Multiple manufacturing partners, open designs

### 10.3 Regulatory Risks
- **Type Acceptance**
  - *Mitigation*: Early regulatory engagement, compliant design practices
- **Export Controls**
  - *Mitigation*: Open source approach, commercial component focus
- **Spectrum Licensing**
  - *Mitigation*: Software-configurable approach, user responsibility model

## 11. Development Timeline

### 11.1 Major Milestones
- **Month 1-2**: Requirements finalization, component selection
- **Month 3-5**: Carrier board design, mechanical design
- **Month 6-8**: First prototype build and bring-up
- **Month 9-12**: Software development, basic networking
- **Month 13-15**: ATAK integration, video systems
- **Month 16-18**: Security implementation, SIGINT functions
- **Month 19-21**: Field testing and optimization
- **Month 22-24**: Production preparation and documentation

### 11.2 Critical Path Items
- Custom carrier board development and manufacturing
- RF front-end design and testing
- ATAK integration and Android compatibility
- Security system implementation and testing
- Field validation and performance optimization

## 12. Future Enhancement Roadmap

### 12.1 Planned Capabilities
- **AI/ML Integration**: Adaptive routing, spectrum management, threat detection
- **Satellite Connectivity**: LEO constellation integration for beyond-LOS
- **Enhanced SIGINT**: Direction finding, signal classification, threat analysis
- **Mesh Expansion**: Support for 100+ node networks
- **5G Integration**: Private 5G network capabilities

### 12.2 Hardware Evolution
- **Next-Generation Processing**: Higher performance ARM or x86 options
- **Advanced RF**: Wider bandwidth SDRs, higher power capabilities  
- **Improved Power**: Solid-state battery technology, energy harvesting
- **Size Optimization**: Miniaturization for covert applications

### 12.3 Ecosystem Development
- **Third-Party Modules**: Standardized interfaces for expansion
- **Commercial Applications**: Adaptation for emergency services, utilities
- **International Variants**: Frequency band adaptation for global markets
- **Training Systems**: Simulation and training applications

## 13. Support and Maintenance

### 13.1 User Support
- **Documentation**: Comprehensive user manuals, technical references
- **Training Materials**: Video tutorials, hands-on training programs  
- **Community Support**: User forums, developer community
- **Professional Support**: Commercial support options available

### 13.2 Maintenance Strategy
- **Field Maintenance**: User-replaceable modules, diagnostic tools
- **Software Updates**: Over-the-air update capability
- **Spare Parts**: Standardized components, replacement part availability
- **Repair Services**: Authorized repair centers, component-level repair

---

**Document Version**: 2.0  
**Last Updated**: September 2025  
**Status**: Final Design Specification  
**Next Review**: Following prototype completion