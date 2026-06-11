# Research: sources/bpf-next/drivers/accel/rocket/rocket_core.h

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_core.h`
- Purpose: core-private definitions for Rocket MMIO access and per-core state.
- Important symbols/configuration: register accessor macros for `pc`, `cna`, and `core` blocks; `struct rocket_core` fields for IRQ, clocks/resets, IOMMU group, in-flight job, reset workqueue, DRM scheduler, and fence sequencing.
- Dependencies: `rocket_registers.h`, GPU scheduler, PM/IRQ/job subsystems.
- Integration role: central structure shared by core setup and job execution paths.
- Study notes: register macros subtract block base enums, so correctness depends on `rocket_registers.h` layout.
