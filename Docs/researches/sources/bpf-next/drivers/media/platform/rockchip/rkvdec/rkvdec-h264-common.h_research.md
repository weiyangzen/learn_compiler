# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264-common.h

Source group: `group-002208-b22c646bab5d`
Grouped report: `Docs/researches/groups/group-002208-b22c646bab5d_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264-common.h`
- Purpose: defines H.264-specific runtime state and hardware-facing packed structs shared by H.264 helpers and backend code.
- Important symbols: `struct rkvdec_h264_scaling_list`, `struct rkvdec_h264_reflists`, `struct rkvdec_h264_run`, `struct rkvdec_rps_entry`, and `struct rkvdec_rps`.
- Dependencies: V4L2 H.264 types, mem2mem/vb2, and shared decoder context types from [`rkvdec.h`].
- Integration role: describes the exact DMA/private-table layout expected by H.264 helper code and register programming code.
- Risks: `__packed` bitfield structs are hardware-layout-sensitive and compiler-layout-sensitive; any field reorder or width change is effectively an ABI change with the decoder block.
- Study notes: `entries[12]` in `struct rkvdec_rps` matches 3 reflists × 4 groups of 8 refs packed by `set_dpb_info()`.
