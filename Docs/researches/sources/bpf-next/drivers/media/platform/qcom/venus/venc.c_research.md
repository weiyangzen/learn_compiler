# Research: sources/bpf-next/drivers/media/platform/qcom/venus/venc.c

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/venc.c`
- Purpose: Qualcomm Venus V4L2 mem2mem encoder implementation. It exposes an encoder `/dev/video*`, negotiates raw NV12 input vs encoded capture formats, manages vb2 queues, and translates V4L2 state into HFI firmware properties.
- Important symbols: `venc_formats`, `find_format*()`, `venc_ioctl_ops`, `venc_vb2_ops`, `venc_hfi_ops`, `venc_set_properties()`, `venc_init_session()`, `venc_start_streaming()`, `venc_encoder_cmd()`. `venc_set_properties()` is the main codec/control-to-firmware bridge.
- Dependencies: V4L2 mem2mem/vb2 DMA-contig APIs, runtime PM, `hfi_*` session/property calls, and many `venus_helper_*()` utilities from local Venus core/helper code. It also depends on `venc_ctrl_init()` from `venc_ctrls.c` for control state population.
- Integration role: one encoder session is created per open (`hfi_session_create()`), then format setup, buffer requirement queries, stream start, HFI callbacks, and PM are all coordinated through `struct venus_inst`.
- Risks/study notes: format negotiation enforces multiple alignment stages (`128`, `32`, then even width/height), so user-visible sizes may change substantially. `V4L2_ENC_CMD_STOP` is implemented by sending an EOS-marked dummy input buffer, which is subtle statefully. Property setup branches on both codec and HFI generation; audit those paths together with the control defaults in `venc_ctrls.c`.
