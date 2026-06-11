# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_fops.c

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_fops.c`
- Purpose: VB2 queue operations and open/release file operations for capture nodes.
- Important symbols/configuration: `atomisp_queue_setup()` lazily forces a default `S_FMT` if userspace skipped it, queries CSS frame info, and allocates stat buffers; `atomisp_buf_init()` builds an `ia_css_frame` backed by HMM-wrapped vmalloc memory; `atomisp_buf_queue()` routes buffers to `activeq` or `buffers_waiting_for_param`; `atomisp_q_video_buffers_to_css()` is the main enqueue loop for output/stat/metadata buffers.
- Dependencies: VB2/vmalloc, CSS frame APIs, HMM memory helpers, atomisp streaming/configuration helpers, and internal per-frame parameter machinery (`frame_params`, `frame_request_config_id`).
- Integration role: this is the userspace buffer ingress path. Once VB2 queues a buffer, this file converts it to CSS buffers and cooperates with `atomisp_ioctl.c` streaming control and `atomisp_compat_css20.c` CSS enqueue functions.
- Risks: default-format fallback is implicit and may hide userspace mistakes; global cache invalidation `wbinvd()` is heavy-handed; metadata/3A/DIS side queues are stateful and can underflow; per-frame parameter handling is explicitly described as ugly legacy behavior.
- Study notes: follow `atomisp_buf_queue()` plus `atomisp_q_video_buffers_to_css()` to understand how buffer ownership moves across `activeq`, `buffers_in_css`, and CSS completion callbacks.
