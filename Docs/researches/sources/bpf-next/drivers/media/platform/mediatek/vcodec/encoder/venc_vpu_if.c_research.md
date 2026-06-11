# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_vpu_if.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_vpu_if.c`
- Purpose: encoder-side firmware transport wrapper and message marshalling.
- Important symbols/configuration: `vpu_enc_init()`, `vpu_enc_set_param()`, `vpu_enc_encode()`, `vpu_enc_deinit()`, plus internal handlers for init and encode acks. It picks legacy, extended, or 34-bit encode message layouts depending on platform flags.
- Dependencies: encoder IPC message structs, firmware send/register APIs, encoder device context list for AP-instance validation.
- Integration role: backends call these helpers to talk to firmware rather than building IPC manually.
- Risks: encode requests require 16-byte-aligned DMA addresses for all planes. `vpu_enc_send_msg()` depends on shared `failure` state being set by the interrupt handler. Unsupported set-param IDs are rejected early.
- Study notes: extended firmware mode augments config with crop-right/crop-bottom/MB count on `VENC_SET_PARAM_ENC`, which is a firmware-specific compatibility detail.
