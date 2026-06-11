# Research: sources/bpf-next/drivers/media/platform/qcom/venus/vdec.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/vdec.c`
- Purpose: V4L2 mem2mem decoder implementation for Venus, covering format negotiation, queue setup, stream start/stop, event handling, session lifecycle, runtime PM, and platform-device registration.
- Important symbols: decoder format table `vdec_formats[]`; format helpers `find_format*()` and `vdec_try_fmt_common()`; queue ops `vdec_queue_setup()`, `vdec_start_streaming()`, `vdec_stop_streaming()`; session/configuration helpers `vdec_output_conf()`, `vdec_session_init()`, `vdec_session_release()`; HFI callbacks `vdec_buf_done()`, `vdec_event_notify()`; probe/open/close functions and `vdec_ioctl_ops`.
- Dependencies: V4L2/vb2/m2m frameworks, `core.h`, `helpers.h`, HFI parser capability helpers, PM helpers, HFI session APIs, firmware revision helpers, and many state/flag fields in `venus_inst`.
- Integration role: user-facing decoder node. It translates V4L2 ioctls and VB2 streaming into HFI session/property/buffer operations, handles dynamic resolution change, drain/EOS, DPB setup, and runtime power/core acquisition.
- Risks and study notes: state machine complexity is high (`VENUS_DEC_STATE_*`, `reconfig`, `drain_active`, `next_buf_last`, `streamon_*`), especially around DRC and stop/start. There is a firmware-specific EOS-address quirk gated only for `IS_IRIS2` and firmware `<= 1.0.87`. Many validations depend on helper-returned buffer requirements matching locally computed frame sizes.
