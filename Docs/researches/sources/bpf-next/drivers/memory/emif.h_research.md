# Research: sources/bpf-next/drivers/memory/emif.h

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/emif.h`
- Purpose: shared EMIF register map, bitfield definitions, timing constants, PHY magic values, and core data structures used by the TI EMIF stack.
- Important symbols/config: `EMIF_*` register offsets/masks, low-power defaults, ZQ/temp alert constants, `struct emif_regs`, exported SRAM/PM symbols and function declarations.
- Dependencies/integration: included by `emif.c` and likely by PM/SRAM support code; also supports assembly-side consumers through the `__ASSEMBLY__` guards.
- Risks/study notes: this is effectively an ABI/control-plane header for multiple compilation domains; changing offsets, masks, or `struct emif_regs` layout has cross-file and possibly assembly/SRAM consequences.
