# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_process.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_process.c`
Purpose: AMDGPU-side runtime processing of RAS events, especially deferred bad-page retirement and interrupt-to-request conversion.

Important symbols/configuration:
- `ras_process_retire_page_dwork()` retries around reset/recovery and calls `ras_umc_handle_bad_pages`.
- `amdgpu_ras_process_init/fini()` manage delayed work and completion state.
- `amdgpu_ras_process_handle_umc_interrupt()` queues a deferred interrupt request into rascore.
- `amdgpu_ras_process_handle_unexpected_interrupt()` marks FED and triggers GPU reset.
- `amdgpu_ras_process_handle_consumption_interrupt()` builds a `ras_event_req`, manages poison-consumption sequence numbers, and enqueues the request.
- `pre_reset/post_reset` pause processing, wait for completion, flush work, then resume.

Dependencies:
- Uses delayed work, completion APIs, reset/recovery state, SR-IOV poison callback hooks, and rascore process helpers.

Integration role:
- Operational bridge from manager interrupt paths to rascore’s event-processing machinery.

Risks:
- Sequence-number correction logic for poison consumption is subtle and depends on FIFO behavior.
- `flush_delayed_work()` in fini/reset paths may block on ongoing work.

Study notes:
- The pause model is explicit: `is_paused` plus `ras_event_done` completion bounds reset interactions.
