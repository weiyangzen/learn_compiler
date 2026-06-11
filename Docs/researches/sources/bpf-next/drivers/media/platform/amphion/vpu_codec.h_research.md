# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_codec.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_codec.h`
- Purpose: shared codec parameter structs exchanged between frontend logic and RPC/interface layers.
- Important symbols/config: `vpu_encode_params` covers formats, geometry, crop, GOP/RC/QP, SAR, and color metadata; `vpu_decode_params` carries codec/output format, display-delay flags, frame-count/end-flag, and user-data buffer info.
- Dependencies/integration: populated by `venc.c`/`vdec.c`, consumed by encoder/decoder-specific RPC backends through `vpu_iface_set_*_params`.
- Risks/study notes: this is effectively a firmware-facing ABI; field ordering/types matter, and decoder `udata.base` is `u32`, so address-width assumptions are implicit.
