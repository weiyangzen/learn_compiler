# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_wb.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_wb.c`
- Purpose: writeback block driver for destination address/format programming, ROI, QoS/CDP, pingpong binding, and clock force control.
- Important symbols: `dpu_hw_wb_setup_format()` assembles output format/pack pattern/strides and writes `WB_OUT_SIZE`; `dpu_hw_wb_roi()` separately programs full image size and ROI window; `dpu_hw_wb_bind_pingpong_blk()` maps pingpong IDs into `WB_MUX`, with special encodings for CWB pingpongs.
- Version gating: QoS LUT path switches to common v13 helper at core `>= 13`; pingpong bind exists for core `>= 5`; clock force control for `>= 9`.
- Dependencies: `msm_format`, shared QoS/CDP helpers, `dpu_hw_wb_cfg`, and WB feature bits from catalog.
- Integration role: writeback encoder paths use this block to emit captured/composited frames into memory.
- Risks/study notes: `WB_DST_YSTRIDE1` is defined twice with the same value, harmless but sloppy; `crop` exists in `dpu_hw_wb_cfg` but is not consumed in this file; format setup initializes several locals (`write_config`, `opmode`, `dst_addr_sw`) to zero without visible feature use.
