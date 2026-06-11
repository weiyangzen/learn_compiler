# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_3_0_0_sh_mask.h

Source group: `group-001459-bffea8952dd0`
Grouped report: `Docs/researches/groups/group-001459-bffea8952dd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_3_0_0_sh_mask.h`
Purpose: bitfield definition companion for ATHUB 3.0.0 registers. For each register field it defines `__SHIFT` and `MASK` macros used to pack/unpack MMIO values.

Important symbols/configuration:
- Router programming fields:
  - `XPB_RTR_SRC_APRTR*__BASE_ADDR`
  - `XPB_RTR_DEST_MAP*__DEST_OFFSET`, `__DEST_SEL`, `__DEST_SEL_RPB`, `__SIDE_OK`, `__APRTR_SIZE`
- CLG programming:
  - `XPB_CLG_CFG*` fields (`WCB_NUM`, `LB_TYPE`, `P2P_BAR`, flush controls)
  - `XPB_CLG_EXTRA*`, `XPB_CLG_*MATCH*`, `*_MSK*` for comparator/mask/unit matching
- P2P/peer BAR fields:
  - `XPB_P2P_BAR_CFG`, `XPB_P2P_BAR0..7`, `XPB_P2P_BAR_SETUP`, `XPB_P2P_BAR_DELTA_*`, `XPB_PEER_SYS_BAR*`
- Flow/status/control:
  - `XPB_CLK_GAT`, `XPB_INTF_CFG`, `XPB_INTF_STS`, `XPB_PIPE_STS`, `XPB_SUB_CTRL`, `XPB_PERF_KNOBS`, `XPB_STICKY*`
- RPB-side controls:
  - policy overrides (`RPB_PASSPW_CONF`, `RPB_BLOCKLEVEL_CONF`)
  - arbitration and BIF scheduling (`RPB_ARB_CNTL*`, `RPB_BIF_CNTL*`, `RPB_VC_SWITCH_RDWR`)
  - power/clock and fabric ports (`ATHUB_MISC_CNTL`, `ATHUB_MEM_POWER_LS`, `RPB_SDPPORT_CNTL`, `RPB_DF_SDPPORT_CNTL`)
  - ATS and performance counters (`RPB_ATS_CNTL*`, `RPB_PERFCOUNTER*`, `RPB_PERF_COUNTER_*`)

Dependencies/integration role:
- Depends conceptually on the matching offset header and whatever register I/O helpers the driver uses.
- Encodes the stable field layout that higher-level code must use instead of hardcoded literals.

Risks:
- Many fields repeat across numbered registers; copy/paste mistakes in consumers are easy.
- Some names are opaque or placeholder-like, e.g. `FIELDNAME0`, `TRIGGERNAME`, `RESERVE`, which limits semantic confidence without external docs.
- Masks use `L`-suffixed literals; callers need correct integer widths to avoid sign/shift bugs in C expressions.

Study notes:
- The header shows hardware intent more clearly than the offset file: routing, P2P aperture translation, QoS/arbitration, clock/power gating, ATS, and performance instrumentation are all first-class concerns.
- For reverse engineering or driver study, group fields by subsystem rather than by numeric address; the repeated patterns make that easier.
