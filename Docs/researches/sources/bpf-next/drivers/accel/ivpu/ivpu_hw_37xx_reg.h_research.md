# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw_37xx_reg.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_37xx_reg.h`
- Purpose: register offsets and field masks for 37xx IP blocks.
- Important symbols: host SS CPR/NOC/ICB/IPC/AON registers, CPU SS watchdog/perf timer/doorbell registers, host interface TCU/TBU controls.
- Dependencies/integration: used by hardware IP code via `REG*` macros and by higher-level init/IRQ/boot routines.
- Risks/study notes: this is a raw register contract; naming distinguishes 37xx-specific semantics like `MSS_CPU` and `LOADING_ADDRESS_LO`.
