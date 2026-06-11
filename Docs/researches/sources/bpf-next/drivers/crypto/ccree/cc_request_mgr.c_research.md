# Research: sources/bpf-next/drivers/crypto/ccree/cc_request_mgr.c

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_request_mgr.c`
- Purpose: central submission/completion engine for CryptoCell requests. It manages the software ring, hardware queue occupancy, backlog queueing, synchronous waits, and interrupt-driven completion dispatch.
- Important symbols: `struct cc_req_mgr_handle` owns queue accounting, locks, dummy completion DMA buffer, backlog list, and deferred completion machinery. `struct cc_bl_item` stores backlogged requests plus copied descriptors.
- Submission path: `cc_send_request()` is the async entry point with optional backlog; `cc_send_sync_request()` adds an artificial completion descriptor and waits on a completion; `send_request_init()` is a stripped-down init-time path used before the normal async framework.
- Queue logic: `cc_queues_status()` checks SW ring space and polls `DSCRPTR_QUEUE_CONTENT` for hardware space. `cc_do_send_request()` enqueues the request in software, issues `wmb()`, writes descriptors, optionally appends the dummy completion descriptor, and decrements tracked free slots.
- Completion path: `complete_request()` schedules deferred handling; `comp_handler()` clears interrupts, samples AXI completion counts, drains completed requests through `proc_completions()`, unmasks completion IRQs, then tries to submit backlog entries with `cc_proc_backlog()`.
- Power integration: every submitted request takes a PM reference in `cc_send_request()` / `cc_send_sync_request()`, and `proc_completions()` releases one via `cc_pm_put_suspend()` after invoking the request callback.
- CPP handling: `cc_cpp_int_masks` and `cc_cpp_int_mask()` map per-slot abort interrupts to completion status for “CPP” requests; non-CPP requests complete with `rc = 0`.
- Risks: `cc_enqueue_backlog()` unconditionally calls `tasklet_schedule(&mgr->comptask)` even though `comptask` is absent when `COMP_IN_WQ` is enabled; that is a visible configuration/compile hazard. `cc_send_sync_request()` ignores interruption return from `wait_for_completion_interruptible()` while waiting for queue space. Queue accounting assumes the hardware-reported content register semantics match the local `q_free_slots` bookkeeping exactly.
- Study notes: read this together with `cc_hw_queue_defs.h` and the ISR bits in `cc_host_regs.h`. The “dummy completion descriptor” explains how synchronous flows reuse the same completion machinery as async requests.
