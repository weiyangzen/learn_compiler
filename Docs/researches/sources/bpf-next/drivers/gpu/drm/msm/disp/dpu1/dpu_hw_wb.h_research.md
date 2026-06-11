# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_wb.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_wb.h`
- Purpose: writeback public API and per-job config struct.
- Important symbols: `struct dpu_hw_wb_cfg` carries destination layout, interface mode, ROI, and crop; `struct dpu_hw_wb_ops` exposes output address/format, ROI, QoS, CDP, clock force, and pingpong binding; `struct dpu_hw_wb` holds reg map, id, caps, and ops.
- Dependencies: catalog, MDSS shared types, top/util helpers, and pingpong enums.
- Integration role: common contract between writeback management code and the WB hardware backend.
- Risks/study notes: like other block APIs, several ops are conditionally populated by hardware generation and feature bits.
