# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_ipi_msg.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_ipi_msg.h`
- Purpose: AP<->VPU encoder IPC wire-format definitions.
- Important symbols/configuration: encoder message IDs, init/set-param/encode/deinit request and ack structs, extended set-param/encode variants, and 34-bit encode message struct. `enum venc_ipi_msg_enc_state` reports frame/partial/skip/error completion states.
- Dependencies: fixed-width integer ABI and `enum venc_set_param_type` semantics.
- Integration role: consumed by `venc_vpu_if.c` and codec backends indirectly through VPU helpers.
- Risks: strict firmware ABI header. There are both legacy and extended paths; field packing and size must remain firmware-compatible.
- Study notes: the 34-bit path widens only frame/bitstream addresses, not the entire protocol.
