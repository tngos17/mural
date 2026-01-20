# Mural Project Roadmap

## Overview
This roadmap outlines planned improvements and feature development for the Mural wall-drawing robot project. Items are organized by priority and development phase.

---

## Phase 1: Core Stability & Configuration (Q1 2026)

### 1.1 Configuration System
**Priority: High** | **Impact: High**

- [ ] Create JSON/YAML configuration file for hardware parameters
- [ ] Move hardcoded constants to configurable settings:
  - Motor speeds and acceleration profiles
  - Geometry measurements (pulley distance, belt characteristics)
  - Bot physical properties (mass, dimensions)
  - Solver parameters (max iterations, termination thresholds)
  - Pen servo timing and positions
- [ ] Add web UI for configuration management
- [ ] Implement configuration validation and safe defaults
- [ ] Support multiple hardware profiles (small/medium/large builds)

**Files affected:** `movement.h`, `movement.cpp`, `pen.cpp`, `display.cpp`

### 1.2 Error Handling & Robustness
**Priority: High** | **Impact: High**

- [ ] Replace sentinel values (-1) with proper state tracking (enums/optionals)
- [ ] Implement structured error types and recovery strategies
- [ ] Add comprehensive file I/O validation and corruption detection
- [ ] Standardize API responses (consistent JSON format with error codes)
- [ ] Improve web UI error handling (replace generic alerts with detailed messages)
- [ ] Add retry logic for network operations
- [ ] Implement graceful degradation for non-critical failures

**Files affected:** `movement.h`, `runner.cpp`, `main.cpp`, `client.js`, `main.ts`

### 1.3 Logging & Debugging Framework
**Priority: Medium** | **Impact: Medium**

- [ ] Implement configurable log levels (DEBUG, INFO, WARN, ERROR)
- [ ] Add conditional compilation for debug code
- [ ] Create structured logging format with timestamps
- [ ] Enable/disable logging via web interface
- [ ] Add log export functionality for troubleshooting
- [ ] Implement performance profiling mode

**Files affected:** All `.cpp` files, add new `logging.h/cpp`

---

## Phase 2: Enhanced Kinematics & Performance (Q2 2026)

### 2.1 Kinematic Model Improvements
**Priority: High** | **Impact: High**

- [ ] Improve tangent point stability calculations
- [ ] Implement coupled force/torque solving for better accuracy
- [ ] Add distributed mass model (vs. point mass assumption)
- [ ] Optimize solver convergence with adaptive step sizing
- [ ] Add real-time belt tension monitoring and compensation
- [ ] Implement dynamic calibration adjustment during long draws

**Files affected:** `movement.cpp`, `movement.h`, `KinematicModel.md`

### 2.2 Path Optimization Enhancements
**Priority: Medium** | **Impact: High**

- [ ] Implement bidirectional segment optimization (TODO in `optimizer.ts:62`)
- [ ] Add configurable compute budget for optimization
- [ ] Implement genetic algorithm or simulated annealing for global optimization
- [ ] Add preview of optimized path with estimated time
- [ ] Support for multi-color drawings (pen change waypoints)
- [ ] Implement adaptive infill density based on image complexity

**Files affected:** `optimizer.ts`, `toCommands.ts`, `infill.ts`

### 2.3 Motion Control Improvements
**Priority: Medium** | **Impact: Medium**

- [ ] Implement adaptive speed based on path complexity
- [ ] Add curve acceleration/deceleration profiles
- [ ] Support for variable line weights (pressure control)
- [ ] Implement lookahead planning for smoother motion
- [ ] Add emergency stop and pause/resume functionality
- [ ] Optimize microstepping configuration

**Files affected:** `movement.cpp`, `runner.cpp`

---

## Phase 3: User Experience & Interface (Q3 2026)

### 3.1 Web Interface Modernization
**Priority: High** | **Impact: High**

- [ ] Redesign UI with modern framework (React/Vue/Svelte)
- [ ] Add real-time drawing preview and progress visualization
- [ ] Implement live bot position tracking on canvas
- [ ] Add image editing tools (crop, rotate, scale, filters)
- [ ] Support drag-and-drop file upload
- [ ] Add drawing history and job queue management
- [ ] Implement mobile-responsive design
- [ ] Add dark mode support

**Files affected:** `data/www/*`, create new frontend framework

### 3.2 Advanced Image Processing
**Priority: Medium** | **Impact: High**

- [ ] Support additional input formats (PNG, JPG, PDF)
- [ ] Add dithering algorithms for photo rendering
- [ ] Implement hatching and cross-hatching styles
- [ ] Add artistic filters (sketch, watercolor, stippling)
- [ ] Support for gradient fills with density variation
- [ ] Implement automatic contrast and edge enhancement
- [ ] Add batch processing capabilities

**Files affected:** `vectorizer.ts`, `tracer.js`, `toSvgJson.ts`

### 3.3 Calibration & Setup Wizard
**Priority: Medium** | **Impact: High**

- [ ] Create step-by-step setup wizard for first-time users
- [ ] Implement automated calibration routines
- [ ] Add visual feedback during calibration
- [ ] Create test pattern drawings for accuracy verification
- [ ] Implement belt tension measurement and guidance
- [ ] Add leveling assistant with angle measurements

**Files affected:** `phases/*`, new wizard UI components

---

## Phase 4: Advanced Features (Q4 2026)

### 4.1 Multi-Bot Support
**Priority: Low** | **Impact: High**

- [ ] Support coordinating multiple bots for larger drawings
- [ ] Implement master/slave configuration
- [ ] Add collision avoidance for multi-bot systems
- [ ] Support tiled image rendering across multiple walls
- [ ] Add cloud synchronization for fleet management

**Files affected:** New architecture, networking layer

### 4.2 AI & Smart Features
**Priority: Low** | **Impact: Medium**

- [ ] Integrate AI-powered image enhancement
- [ ] Implement automatic style transfer
- [ ] Add intelligent infill pattern selection
- [ ] Support for text-to-image generation
- [ ] Implement adaptive error correction using camera feedback
- [ ] Add voice control integration

**Files affected:** New AI processing module, potentially cloud integration

### 4.3 Advanced Sensors & Feedback
**Priority: Medium** | **Impact: High**

- [ ] Add camera module for visual feedback
- [ ] Implement closed-loop position verification
- [ ] Add belt tension sensors
- [ ] Support for automatic surface detection
- [ ] Implement adaptive correction based on surface irregularities
- [ ] Add IMU for tilt detection and compensation

**Files affected:** New hardware integration, `movement.cpp`, `main.cpp`

### 4.4 Alternative Drawing Methods
**Priority: Low** | **Impact: Medium**

- [ ] Support for spray paint adapter
- [ ] Add laser engraving mode
- [ ] Support for chalk/charcoal drawing
- [ ] Implement UV reactive ink mode
- [ ] Add support for erasable markers (whiteboard mode)

**Hardware:** New end-effector designs

---

## Phase 5: Ecosystem & Community (Ongoing)

### 5.1 Testing & Quality Assurance
**Priority: High** | **Impact: High**

- [ ] Create unit test suite for kinematic model
- [ ] Add integration tests for path optimization
- [ ] Implement hardware-in-the-loop testing
- [ ] Create regression test suite
- [ ] Add continuous integration pipeline
- [ ] Implement automated performance benchmarking

**Files:** New `test/` directory

### 5.2 Documentation & Tutorials
**Priority: High** | **Impact: High**

- [ ] Create video assembly tutorials
- [ ] Write troubleshooting guide
- [ ] Document API for third-party integrations
- [ ] Create developer contribution guidelines
- [ ] Add hardware variant documentation
- [ ] Write tuning and optimization guides
- [ ] Create gallery of community drawings

**Files:** Expand documentation, create `docs/` directory

### 5.3 Developer Tools
**Priority: Medium** | **Impact: Medium**

- [ ] Create simulator for testing without hardware
- [ ] Add G-code import/export support
- [ ] Implement plugin system for custom processing
- [ ] Create CLI tools for batch operations
- [ ] Add REST API for remote control
- [ ] Support for MQTT/WebSocket real-time updates

**Files:** New tooling directory, API layer

### 5.4 Community & Distribution
**Priority: Medium** | **Impact: High**

- [ ] Create online drawing gallery and sharing platform
- [ ] Implement cloud backup for drawings
- [ ] Add marketplace for custom styles and filters
- [ ] Create builder community forum
- [ ] Establish hardware certification program
- [ ] Partner with makerspaces for workshops

**External:** Community platform development

---

## Performance Targets

### Current Baseline
- Drawing speed: ~500 steps/sec (print), ~1500 steps/sec (move)
- Calibration time: ~5-10 minutes
- Position accuracy: ±2mm (estimated)
- Image processing: Variable by complexity

### Phase 1 Targets (Q1 2026)
- Reduce calibration time: <3 minutes
- Improve position accuracy: ±1mm
- Reduce setup errors: 50% reduction in user-reported issues

### Phase 2 Targets (Q2 2026)
- Increase drawing speed: 30% improvement
- Position accuracy: ±0.5mm
- Path optimization: 20% reduction in drawing time

### Phase 3 Targets (Q3 2026)
- Setup time for new users: <30 minutes (first draw)
- Image processing time: <10 seconds for typical SVG
- User satisfaction: 90%+ positive feedback

### Phase 4 Targets (Q4 2026)
- Support 95%+ of submitted images
- Drawing accuracy: ±0.3mm
- Multi-bot coordination: Seamless operation

---

## Technical Debt & Maintenance

### Ongoing Priorities
- [ ] Refactor phase system for better extensibility
- [ ] Migrate from jQuery to modern JavaScript
- [ ] Optimize memory usage on ESP32
- [ ] Reduce web bundle size
- [ ] Update dependencies and security patches
- [ ] Performance profiling and optimization

### Code Quality Goals
- [ ] Achieve >80% test coverage
- [ ] Establish coding standards and linting
- [ ] Implement automated code review
- [ ] Document all public APIs
- [ ] Reduce cyclomatic complexity in core functions

---

## Success Metrics

### Community Engagement
- GitHub stars: 1000+ (current baseline for growth)
- Active builders: 100+ documented builds
- Community contributions: 50+ merged PRs
- Forum engagement: Active discussions

### Technical Excellence
- Build success rate: >95%
- Drawing completion rate: >98%
- Reported bugs: <5 critical bugs per release
- Performance: Consistent improvement across releases

### User Satisfaction
- First-draw success rate: >90%
- Net Promoter Score: >8/10
- Documentation clarity: >4/5 rating
- Support response time: <24 hours

---

## Contributing

This roadmap is a living document. Community input is welcome:
- Discuss priorities in GitHub Discussions
- Submit feature requests via GitHub Issues
- Vote on features using issue reactions
- Contribute implementations via Pull Requests

For major feature proposals, please open a discussion before significant development work.

---

## License

All improvements maintain the project's CC BY-NC 4.0 license.

**Last Updated:** January 20, 2026
