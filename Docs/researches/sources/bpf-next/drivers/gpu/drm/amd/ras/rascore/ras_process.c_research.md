# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_process.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_process.c`
Purpose: asynchronous RAS event worker managing a FIFO of poison/reset events plus a kthread-driven UMC/non-UMC processing loop. Important symbols: `ras_process_init/fini`, `ras_process_handle_ras_event`, `ras_process_add_interrupt_req`, `ras_process_umc_event`, `ras_process_thread`; depends on `ras_core_event_notify`, `ras_core_update_ecc_info`, `ras_core_query_block_ecc_data`, `ras_umc_log_pending_bad_bank`; integration role is deferred work execution after interrupts or polling wakeups; risks: `kfifo_len(&event_fifo)` is treated like an event count even though the FIFO stores raw bytes, and `kthread_run` failure is checked against `NULL` instead of `IS_ERR`, which is a visible kernel-API misuse.
