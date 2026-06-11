# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hwio.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hwio.h`
- Purpose: raw top-level register offsets and bitfield macros for MDP/DPU IO space.
- Important symbols: interrupt/status registers, split-display control registers, danger/safe status, watchdog timer control/load registers, `MDP_VSYNC_SEL`, `HDMI_DP_CORE_SELECT`, and `MDP_DP_PHY_INTF_SEL` masks.
- Dependencies: includes `dpu_hw_util.h` for shared bit helpers and types.
- Integration role: used directly by `dpu_hw_top.c`, snapshot logic, and potentially other low-level code when programming top registers.
- Risks/study notes: this file is pure register metadata; correctness depends entirely on SoC generation matching these offsets, so mixed use with non-top base addresses would be catastrophic.
