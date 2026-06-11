# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy-3ph-1-0.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy-3ph-1-0.c`
- Purpose: hardware-specific CSIPHY ops for Qualcomm “3phase v1.0” blocks, covering reset, IRQ ack, lane enable/disable, HW version read, settle-count computation, and per-SoC register programming.
- Important symbols: `struct csiphy_lane_regs` is the compact register-script format; the large `lane_regs_*[]` tables encode SoC-specific PHY sequences; `csiphy_ops_3ph_1_0` exports the implementation; `csiphy_init()` selects `lane_regs`, `offset`, and `common_status_offset` by `CAMSS_*` version.
- Dependencies/integration: uses `struct csiphy_device`, `struct csiphy_device_regs`, and `camss->res->version` from the common CAMSS layer; `csiphy_lanes_enable()` dispatches between legacy per-lane programming (`csiphy_gen1_config_lanes`) and table-driven GEN2 programming (`csiphy_gen2_config_lanes`).
- Risks/study notes: `csiphy_gen2_config_lanes()` explicitly skips `CSIPHY_SKEW_CAL` and `CSIPHY_DNP_PARAMS`, so skew calibration is not applied here; `csiphy_settle_cnt_calc()` returns `0` when link frequency is unknown, which silently weakens timing programming; `lane_mask` is passed into `csiphy_lanes_enable()` but not used there; most correctness lives in opaque register tables, so bring-up/debug means diffing the chosen `lane_regs_*[]` script first.
