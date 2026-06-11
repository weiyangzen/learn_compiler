# Research: sources/bpf-next/drivers/media/platform/amphion/vdec.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vdec.c`
- Purpose: V4L2 mem2mem decoder frontend for Amphion; owns format negotiation, decoder controls, buffer lifecycle, drain/EOS handling, dynamic resolution change, and frame-store bookkeeping on top of firmware session APIs.
- Important symbols/config: `vdec_t` is the per-instance state hub; `vdec_formats[]` defines supported coded/raw formats and sibling planar layouts; `vdec_inst_ops` wires decoder behavior into generic instance management; frame-store logic centers on `vdec_attach_frame_store()`, `vdec_response_frame()`, `vdec_release_curr_frame_store()`, and `req_frame_count`/`seq_tag`.
- Dependencies/integration: tightly coupled to V4L2 m2m/vb2 APIs, `vpu_session_*` command transport, RPC-fed events (`VPU_MSG_ID_*`), helper format/plane sizing utilities, and firmware-provided `vpu_dec_codec_info`/`vpu_dec_pic_info`.
- Risks/study notes: state machine is subtle (`SEEK`, `DRAIN`, typoed `DYAMIC_RESOLUTION_CHANGE`); slot reuse and `curr`/`pend` transitions can race with userspace buffer churn; EOS and source-change behavior depends on empty done-lists and `last_buffer_dequeued`; forced abnormal frame responses on `seq_tag` changes are worth tracing when debugging renegotiation bugs.
