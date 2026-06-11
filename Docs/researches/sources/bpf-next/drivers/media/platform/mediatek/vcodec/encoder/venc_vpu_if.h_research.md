# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_vpu_if.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_vpu_if.h`
- Purpose: declares encoder VPU instance state and transport helper prototypes.
- Important symbols/configuration: `struct venc_vpu_inst` stores ack state, encode state, returned bitstream size/keyframe flag, mapped VSI, and IPI ID.
- Dependencies: encoder driver and generic encoder argument types.
- Integration role: embedded into codec backends such as `venc_h264_inst` and `venc_vp8_inst`.
- Risks: `state/bs_size/is_key_frm` are populated asynchronously from firmware acks; callers must only trust them after a completed IPC round trip.
- Study notes: smaller than decoder-side VPU state because encoder ABI/version handling is simpler in this subset.
