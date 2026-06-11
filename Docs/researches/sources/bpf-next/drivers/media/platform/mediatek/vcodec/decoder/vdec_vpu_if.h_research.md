# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_vpu_if.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_vpu_if.h`
- Purpose: declares decoder VPU instance state and exported transport helpers.
- Important symbols/configuration: `struct vdec_vpu_inst` stores message IDs, mapped `vsi`, ABI version/`inst_id`, context pointer, ack state, and framebuffer sizes returned by firmware.
- Dependencies: decoder context type and IPI handler type from common firmware headers.
- Integration role: embedded inside codec-specific decoder instances like VP9.
- Risks: `vsi` points into firmware-shared memory, so consumers must treat it as ABI-coupled shared state.
- Study notes: `fb_sz[]` is only filled through `GET_PARAM_PIC_INFO` ack handling.
