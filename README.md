# UE VR Framework

An original, open-source virtual reality framework for Unreal Engine 5, built around OpenXR, physics-based interaction and a modular C++ core with Blueprint-friendly APIs.

> **Status: Early development.** This repository is the starting point for the project. There is no installable plugin or supported engine version yet.

## Project goals

VR projects should be able to start with a solid interaction foundation without committing to a large, monolithic game template. The framework aims to provide reusable components that are easy to extend, inspect and replace.

- **OpenXR-first:** hardware-independent tracking and input where supported.
- **Physics-driven interaction:** responsive hands, reliable grasping, collision and manipulation.
- **Modular architecture:** independent components for locomotion, interaction and avatar systems.
- **C++ and Blueprint:** native implementation with accessible Blueprint extension points.
- **Performance and comfort:** predictable physics, configurable movement and measurable frame-time budgets.

## Roadmap

| Milestone | Scope | Status |
| --- | --- | --- |
| 01 — Foundation | Runtime plugin, minimal test project and OpenXR input | Planned |
| 02 — Interaction | Tracked hands, grabbing, releasing and object manipulation | Planned |
| 03 — Locomotion | Smooth movement, snap turning and teleportation | Planned |
| 04 — Embodiment | Full-body avatar and inverse kinematics | Planned |
| 05 — Gameplay systems | Inventory, attachments and physical controls | Planned |
| 06 — Validation | Standalone demo, compatibility matrix, tests and documentation | Planned |

The first milestone is a small, reproducible VR interaction prototype. Additional systems will follow once the foundations are stable.

## Getting started

The framework is not yet distributed as a functional plugin. Build instructions, supported Unreal Engine versions and tested hardware will be documented once the first working prototype is available.

## Contributions

Issues and focused pull requests are welcome. Please include reproduction steps, engine version and headset/runtime details when reporting bugs. Contributions must be original or include compatible licenses and attribution. Do not submit proprietary Marketplace assets or code without explicit permission.

## License

The original code and documentation in this repository are released under the [MIT License](LICENSE). Unreal Engine and any separately licensed third-party material remain subject to their respective terms.

This is an independent project, not a fork or redistribution of VRGK or any other existing VR framework. It is not affiliated with Epic Games.
