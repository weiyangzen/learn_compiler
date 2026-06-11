# Research: sources/bpf-next/kernel/events/ring_buffer.c

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/events/ring_buffer.c`
Purpose: implementation of perf event ring buffers and AUX buffers, including record reservation/publication, wakeups, buffer allocation, and mmap page lookup.

Important symbols/configuration:
- `perf_output_get_handle()` / `perf_output_put_handle()`: manage nested writers and publish `data_head` only for the outermost writer.
- `__perf_output_begin()`: reserves space, handles paused buffers, lost-event synthesis, forward/backward writing, and watermark updates.
- `perf_aux_output_begin()` / `perf_aux_output_end()`: AUX producer API for PMU drivers, with separate nesting/refcounting and overwrite-vs-non-overwrite behavior.
- `rb_alloc_aux()` / `rb_free_aux()`: AUX page allocation and PMU-specific `setup_aux` / `free_aux` integration.
- `rb_alloc()` / `rb_free()`: main ring-buffer allocation, with separate non-`vmalloc` and `CONFIG_PERF_USE_VMALLOC` implementations.
- `perf_mmap_to_page()`: maps user-visible offsets into main or AUX backing pages, with bounds checks and `array_index_nospec()` on AUX indexing.

Dependencies/integration:
- Consumes `struct perf_buffer` and macros from `internal.h`.
- Integrates with perf events (`event->rb`, `pending_irq`, `lost_samples`, sample-id helpers) and PMU callbacks (`setup_aux`, `free_aux`, capability flags).
- Relies on RCU for `event->rb` lifetime in main output paths, but uses explicit buffer refcounts for AUX because AUX transactions may span PMU add/del windows.

Risks:
- Memory ordering is critical; comments explicitly pair kernel barriers with userspace head/tail synchronization. Any change to reservation/publication ordering is high risk.
- Nested writer handling is intentionally NMI-safe but subtle; stale head publication is avoided by retry logic in `perf_output_put_handle()`.
- AUX lifetime rules are easy to violate: `aux_mmap_count`, `aux_refcount`, and `aux_nest` prevent freeing pages while in-atomic producers still use them.
- In overwrite AUX mode with `PERF_PMU_CAP_AUX_NO_SG`, allocation must end up as one contiguous chunk; otherwise setup fails.

Study notes:
- Read `__perf_output_begin()` together with `perf_output_put_handle()`; they are a matched protocol for reservation, visibility, and wakeups.
- The file has two distinct data paths: normal perf samples into `data_pages[]`, and PMU-owned raw traces into AUX pages. Their synchronization models overlap but are not identical.
