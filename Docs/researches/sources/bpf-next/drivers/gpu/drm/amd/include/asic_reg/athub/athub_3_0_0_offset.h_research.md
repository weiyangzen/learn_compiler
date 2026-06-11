# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_3_0_0_offset.h

Source group: `group-001459-bffea8952dd0`
Grouped report: `Docs/researches/groups/group-001459-bffea8952dd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_3_0_0_offset.h`
Purpose: generated register-offset map for ATHUB 3.0.0. It gives symbolic names for MMIO register addresses, split into two visible blocks: `athub_xpbdec` at base `0x3000` and `athub_rpbdec` at base `0x31b0`.

Important symbols/configuration:
- `regXPB_RTR_SRC_APRTR0..13` and `regXPB_RTR_DEST_MAP0..13` define router aperture source/destination programming slots.
- `regXPB_CLG_CFG0..7`, `regXPB_CLG_EXTRA*`, `regXPB_CLG_*MATCH*` expose CLG-related control/match registers.
- `regXPB_P2P_BAR_CFG`, `regXPB_P2P_BAR0..7`, `regXPB_PEER_SYS_BAR0..13` describe peer-to-peer BAR and peer system BAR programming.
- `regXPB_CLK_GAT`, `regXPB_INTF_CFG`, `regXPB_PIPE_STS`, `regXPB_SUB_CTRL`, `regXPB_STICKY`, `regXPB_MISC_CFG` cover clocking, interface tuning, status, reset/stall control, and sticky diagnostics.
- `regRPB_*` registers cover passpw/blocklevel/tag config, arbitration, BIF/SDP/ATS control, and perf counters.
- Every register also has a `_BASE_IDX` macro; all visible ones are `0`, so bank selection is external or unused here.

Dependencies/integration role:
- Pure preprocessor header; no code or types.
- Intended to be paired with field-mask headers when constructing register values.
- Acts as ABI-like hardware metadata for low-level ATHUB programming; correctness depends on matching the exact IP version.

Risks:
- Version skew is the main hazard: names overlap across generations, but offsets can move.
- Gaps in numbering are meaningful; e.g. `0x0033` is absent, so consumers must not assume contiguity.
- Manual edits are high risk because these tables are large, repetitive, and likely auto-generated from hardware specs.

Study notes:
- Read this as a map only: register meaning comes from companion mask/shift definitions.
- The visible structure suggests XPB handles routing/P2P/front-end controls, while RPB handles arbitration, ATS, NBIF/DF links, and performance monitoring.
