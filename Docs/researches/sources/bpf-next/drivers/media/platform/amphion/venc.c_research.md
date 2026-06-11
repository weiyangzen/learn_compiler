# Research: sources/bpf-next/drivers/media/platform/amphion/venc.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/venc.c`
- Purpose: V4L2 mem2mem encoder frontend; manages encode controls, crop/frame-rate negotiation, memory-resource setup, encoded-frame delivery, EOS/drain, and source/capture queue enablement.
- Important symbols/config: `venc_t` carries encode params plus transient state (`input_ready`, `bitrate_change`, `frames`, `enable`, `stopped`); `venc_formats[]` exposes NV12/NV12M input and H.264 output; `venc_ctrl_init()` defines the H.264/RC/VUI control surface; `venc_request_mem_resource()` maps firmware memory requests into DMA allocations.
- Dependencies/integration: uses V4L2 m2m/vb2, generic session commands, stream-buffer helpers, and firmware callbacks through `get_one_frame`/`input_done`/`stop_done`; capture-side payload extraction assumes accessible stream buffer memory.
- Risks/study notes: `venc_g_parm()`/`venc_s_parm()` operate on `parm.capture` even for output types, matching mem2mem conventions but easy to misread; stop waits on `venc->wq` and marks hangs; capture delivery strips leading bytes for start-code cleanup, so output payload may differ from raw firmware frame size.
