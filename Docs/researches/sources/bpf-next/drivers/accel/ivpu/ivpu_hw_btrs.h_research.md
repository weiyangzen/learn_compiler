# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs.h`
- Purpose: buttress public API and shared constants.
- Important symbols: profiling-frequency constants, DCT defaults, and declarations for workpoint, D0i3, reset, IRQ, telemetry, diagnosis, and platform APIs.
- Dependencies/integration: included by HW/FW/PM code and re-exports register headers plus `ivpu_hw_reg_io.h`.
- Risks/study notes: broad include surface makes it a central coupling point for low-level register code.
