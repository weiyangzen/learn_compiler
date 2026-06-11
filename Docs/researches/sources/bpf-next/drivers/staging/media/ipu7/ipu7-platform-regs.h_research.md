# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-platform-regs.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-platform-regs.h`
- Purpose: common platform-level UC/IRQ/printf register definitions for ISYS and PSYS.
- Important symbols: `IS_BASE`, `IS_UC_CTRL_BASE`, `PS_BASE`, `TO_SW_IRQ_CNTL_*`, `PRINTF_*`, `IS_UC_TO_SW_IRQ_MASK`, and PSYS-specific IRQ/power-domain constants.
- Integration role: used by ISYS core to enable firmware-to-software IRQs, configure firmware printf behavior, and identify UC-local memory offsets.
- Risks: the header mixes ISYS and PSYS definitions in one namespace; callers must choose the correct base domain manually.
- Study notes: `TO_SW_IRQ_MASK` and `TO_SW_IRQ_FW` are central to the ISR loop in `ipu7-isys.c`.
