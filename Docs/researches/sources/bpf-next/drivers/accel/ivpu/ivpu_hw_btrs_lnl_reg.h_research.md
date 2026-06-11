# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs_lnl_reg.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs_lnl_reg.h`
- Purpose: LNL-generation buttress MMIO register/field definitions.
- Important symbols: interrupt/error logs, PCODE mailbox shadow/status, workpoint payloads/command, PLL/CDYN/fuse registers, `VPU_STATUS`, IP reset, D0I3 control, telemetry.
- Dependencies/integration: consumed by `ivpu_hw_btrs.c` through `REG_*` helpers.
- Risks/study notes: many operations in `ivpu_hw_btrs.c` depend on individual field masks here for polling and logging; any mismatch would break recovery/state transitions.
