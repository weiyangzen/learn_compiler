# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_pingpong.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_pingpong.c`
- Purpose: pingpong block driver covering tear-check, autorefresh, dither, and DSC-related controls, with version-gated feature enablement.
- Important symbols: `dpu_hw_pp_enable_te()` programs all tear-check timing registers and enables `PP_TEAR_CHECK_EN`; `dpu_hw_pp_disable_autorefresh()` disables external TE, clears autorefresh, polls `wr_ptr_line_count`, then restores TE; dither uses a compact `dither_depth_map[]` and writes a 4-bit matrix packing loop.
- Version gating: tear-check/autorefresh ops only exist for core `< 5`; DSC setup/enable/disable only for core `< 7`; dither only for core `>= 3`.
- Dependencies: uses `dpu_hw_tear_check` and `dpu_hw_pp_vsync_info` structs from `dpu_hw_mdss.h`, timeouts from `dpu_kms.h`, tracepoints from `dpu_trace.h`, and sub-block offsets from `dpu_pingpong_cfg`.
- Integration role: provides timing-critical panel support for command-mode displays and older DSC hookup; initialized per catalog pingpong block.
- Risks/study notes: `dither_depth_map` indexes are taken directly from cfg bitdepth values with no bounds checks; `disable_autorefresh()` busy-waits with time-based polling and depends on accurate `vdisplay`; only older cores get TE ops, so callers must guard for NULL function pointers.
