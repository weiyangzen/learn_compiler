# Research: sources/bpf-next/drivers/media/platform/qcom/venus/helpers.c

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/helpers.c`
- Purpose: high-volume session helper layer for buffer sizing, internal/DPB buffer management, V4L2↔HFI format/profile mapping, queue submission, start/stop streaming, and decoder/encoder property setup.
- Important symbols: DPB/internal buffer alloc/free paths (`venus_helper_alloc_dpb_bufs`, `venus_helper_intbufs_alloc`), queueing (`venus_helper_vb2_buf_queue`, `session_process_buf`), sizing (`venus_helper_get_framesz*`), property setters (`venus_helper_set_*`), format selection (`venus_helper_get_out_fmts`), and timestamp metadata preservation.
- Dependencies/integration: sits between V4L2/vb2/m2m and HFI session ops; depends on `hfi_platform` for computed buffer requirements, `pm_helpers` for load scaling, and `core.h` state/format data.
- Risks/study notes: this file encodes much of the real session behavior; visible bug risk exists in `venus_helper_alloc_dpb_bufs()` where failure after `dma_alloc_attrs()` but before list insertion frees the struct without freeing DMA memory; dynamic-vs-static buffer mode behavior is version/capability dependent and worth tracing carefully.
