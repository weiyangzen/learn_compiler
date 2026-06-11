# Research: sources/bpf-next/drivers/gpu/drm/i915/vlv_iosf_sb_reg.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/vlv_iosf_sb_reg.h`
Pure register-definition header for IOSF sideband/PUNIT/CCK register addresses and bitfields. It covers power-gating states, GPU/media frequency fuses and requests, DSI PLL controls, DDR forcing, and clock-control fields. Dependencies are only preprocessor consumers; integration role is binary-tooling/ABI relevant because these constants encode the sideband register contract. Risk/study note: correctness here is critical and easy to regress silently since many fields are packed macros used across suspend/power/display code.
