# Research: sources/bpf-next/drivers/comedi/drivers/addi_tcw.h

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_tcw.h`
- Purpose: shared register/bit definitions for ADDI timer/counter/watchdog blocks used by multiple drivers.
- Important symbols: base offsets `ADDI_TCW_VAL_REG`, `RELOAD_REG`, `TIMEBASE_REG`, `CTRL_REG`, `STATUS_REG`, `IRQ_REG`, warning/sync registers; control bits such as `ADDI_TCW_CTRL_CNTR_ENA`, `ADDI_TCW_CTRL_TIMER_ENA`, `ADDI_TCW_CTRL_IRQ_ENA`, `ADDI_TCW_STATUS_OVERFLOW`.
- Dependencies: header-only; consumed by drivers and the shared watchdog module.
- Integration role: establishes a common ABI for board-specific TCW wrappers, enabling generic watchdog code and partially generic timer/counter handlers.
- Study note: some fields are generic supersets, and not every board uses every register/bit.
