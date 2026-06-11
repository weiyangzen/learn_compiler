# Research: sources/bpf-next/kernel/events/internal.h

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/events/internal.h`
Purpose: internal perf-events header for ring-buffer/AUX-buffer management, copy helpers, recursion tracking, and architecture feature shims.

Important symbols/configuration:
- `struct perf_buffer`: combined metadata for main perf ring buffer and AUX area, with refcounts, mmap bookkeeping, wakeup thresholds, and page arrays.
- `rb_toggle_paused()`, `rb_has_aux()`, `perf_data_size()`, `perf_aux_size()`: small state/size helpers used by ring-buffer code.
- `DEFINE_OUTPUT_COPY` macro family: generates fast page-wrapping copy helpers (`__output_copy`, `__output_skip`, `__output_copy_user`).
- `get_recursion_context()` / `put_recursion_context()`: per-interrupt-context recursion guard using `interrupt_context_level()`.
- `arch_perf_have_user_stack_dump()` and `perf_user_stack_pointer()` abstract optional user-stack-dump support.

Dependencies/integration:
- Included by perf event internals; `ring_buffer.c` depends heavily on the `perf_buffer` layout and copy macros.
- Bridges generic code with arch hooks such as `arch_perf_out_copy_user` and config options like `CONFIG_PERF_USE_VMALLOC` and `CONFIG_HAVE_PERF_USER_STACK_DUMP`.

Risks:
- The output-copy macros are dense and rely on caller-maintained `perf_output_handle` invariants; page advancement bugs here would corrupt perf records.
- `rb_toggle_paused()` treats “no data pages” as implicitly paused, which is a correctness condition for callers that only check `rb->paused`.
- `get_recursion_context()` assumes `recursion[]` is sized for all interrupt contexts.

Study notes:
- This header is more about performance and invariants than policy; the copy macros and `perf_buffer` field semantics are the key pieces to understand before reading `ring_buffer.c`.
- The AUX fields are not an addon struct; they are embedded into the same `perf_buffer`, so main-buffer and AUX lifetimes are coupled by refcount rules.
