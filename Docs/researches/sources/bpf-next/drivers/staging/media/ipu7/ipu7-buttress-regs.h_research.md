# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-buttress-regs.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-buttress-regs.h`
- Purpose: register map and bit definitions for the IPU7 buttress/power/security/IPC block and related PB registers.
- Important symbols: hundreds of `BUTTRESS_REG_*` offsets, IRQ bit definitions, power-state masks, UCX control bits, security and D2D/NDE controls.
- Integration role: single source of truth for MMIO offsets used by boot, buttress power/auth logic, and IRQ handling.
- Risks: macro density is high and errors are expensive; one visible macro appears malformed: `BUTTRESS_REG_PS_AB_REGION_MAX_ADDRESS0` references `(i)` but is not itself parameterized.
- Study notes: pair this with `ipu7-buttress.c`; nearly every MMIO access there is a thin wrapper around these constants.
