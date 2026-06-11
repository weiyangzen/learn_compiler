# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_if.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_if.h`
- Purpose: public decoder interface/types shared across decoder modules.
- Important symbols/configuration: `enum vdec_fb_status`, `enum vdec_get_param_type`, `struct vdec_fb_node`, and extern declarations for each codec backend interface.
- Dependencies: includes `mtk_vcodec_dec.h` for common decoder types.
- Integration role: defines the ABI between generic decoder glue and codec-specific implementations; `GET_PARAM_*` values are also reused in VPU IPC.
- Risks: comments indicate ownership/lifetime rules for returned buffers; violating them would cause stale buffer use.
- Study notes: keep enum ordering stable where firmware/users depend on numeric values.
