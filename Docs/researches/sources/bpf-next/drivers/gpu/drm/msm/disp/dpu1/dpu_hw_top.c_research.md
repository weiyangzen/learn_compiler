# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_top.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_top.c`
- Purpose: top-level MDP block driver for split display, clock force control, danger/safe status reads, watchdog/vsync routing, DP PHY mapping, and HDMI/DP audio select.
- Important symbols: `dpu_hw_setup_split_pipe()` programs lower/upper split control plus `SPLIT_DISPLAY_EN`; `dpu_hw_setup_vsync_sel()` updates per-pingpong source fields in `MDP_VSYNC_SEL` and may arm watchdog timers; `dpu_hw_dp_phy_intf_sel()` encodes interface-to-PHY mapping with `FIELD_PREP`.
- Version gating: vsync setup differs for `<5` and `<8`; DP PHY selection appears only for `>=5`; audio select only for core 4 or 5.
- Dependencies: top-register offsets from `dpu_hwio.h`, clock control definitions from catalog, and shared status structs from `dpu_hw_top.h`.
- Integration role: `dpu_kms_hw_init()` instantiates this object and later uses it for platform-specific setup like SC8180X DP PHY routing.
- Risks/study notes: `pp_offset` table in `dpu_hw_setup_vsync_sel()` is hardcoded and only covers a small pingpong range; unsupported `ppnumber` entries are silently skipped.
