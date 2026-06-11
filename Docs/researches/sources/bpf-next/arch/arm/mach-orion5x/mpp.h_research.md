# Research: sources/bpf-next/arch/arm/mach-orion5x/mpp.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/mpp.h`
Purpose: declarative encoding of Orion5x MPP options and per-variant availability. It defines the `MPP(...)` bit-packing macro, variant masks, symbolic pin functions (`GPIO`, `UART`, `SATA_LED`, `NAND`, etc.), and `MPP_MAX`. Integration role: compile-time pinmux vocabulary for all Orion board files. Risks/study: this is effectively a board-configuration DSL; wrong availability bits can silently misconfigure pins.
