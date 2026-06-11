# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs_mtl_reg.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs_mtl_reg.h`
- Purpose: MTL-generation buttress MMIO register/field definitions.
- Important symbols: interrupt status, workpoint payloads/command, current PLL, fuses, local/global interrupt masks, `VPU_STATUS`, D0I3/IP reset, telemetry, ATS/UFI error logs.
- Dependencies/integration: MTL path in `ivpu_hw_btrs.c`.
- Risks/study notes: unlike LNL, frequency and config semantics differ and include explicit PLL lock polling.
