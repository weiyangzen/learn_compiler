# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp_v13.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp_v13.c`
- Purpose: v13+ SSPP implementation adapting the generic SSPP logic to the newer common/REC register map.
- Important symbols: `dpu_hw_sspp_calculate_rect_off()` chooses `sspp_rec0_blk.base` or `sspp_rec1_blk.base`; v13 wrappers translate to REC-local register offsets for format, rects, source address, solid fill, CDP, QoS, and clock force.
- Dependencies: reuses generic helpers from `dpu_hw_sspp.h` and `dpu_hw_util.c`; requires catalog-provided REC block bases.
- Integration role: `dpu_hw_sspp_init()` dispatches here for `core_major_ver >= 13`, keeping higher layers on the same ops contract.
- Risks/study notes: v13 source-address packing differs from older code by always writing all plane addresses within the selected REC block; QoS programming uses a different common register window, so mixed-version assumptions would be wrong.
