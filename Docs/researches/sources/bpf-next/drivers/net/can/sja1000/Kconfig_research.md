# Research: sources/bpf-next/drivers/net/can/sja1000/Kconfig

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/Kconfig`
Purpose: Menu and per-board config options for SJA1000-based CAN drivers.

Important symbols/configuration:
- `menuconfig CAN_SJA1000` is the umbrella.
- Individual transport/board drivers: EMS PCI/PCMCIA, Fintek F81601, Kvaser PCI, PEAK PCI/PCMCIA, generic PLX, ISA, platform, TS-CAN1.
- Dependencies vary by bus type (`PCI`, `PCMCIA`, `HAS_IOPORT`, `HAS_IOMEM`, `COMPILE_TEST`, etc.).

Dependencies:
- Generic SJA1000 core plus bus/framework-specific subsystems.

Integration role:
- Establishes the driver family and lets board-specific wrappers build against the common SJA1000 logic.

Risks:
- Several help texts document board assumptions but no DT/firmware abstraction; many drivers are legacy board-specific probes.

Study notes:
- Use this file to understand which following sources are thin wrappers around the common `sja1000` core.
