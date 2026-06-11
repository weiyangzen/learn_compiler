# Research: sources/bpf-next/kernel/bpf/stream.c

Source group: `group-003905-bca6179c9bcd`
Grouped report: `Docs/researches/groups/group-003905-bca6179c9bcd_research.md`

## `sources/bpf-next/kernel/bpf/stream.c`

Provides a per-program streaming/logging facility for BPF programs, with kernel-side buffering, staged formatting, readout to userspace, and BPF kfunc entry points. The data model is `struct bpf_stream_elem` nodes stored first in a lockless `llist` log, then exposed through a mutex-protected backlog for ordered consumption.

Core mechanics:
- Allocation/push: `bpf_stream_elem_alloc()`, `__bpf_stream_push_str()`, `bpf_stream_push_str()`.
- Capacity control: `bpf_stream_consume_capacity()` and `bpf_stream_release_capacity()` enforce `BPF_STREAM_MAX_CAPACITY` using an atomic byte counter.
- Ordered reading: `bpf_stream_backlog_fill()` drains and reverses the `llist`, and `bpf_stream_read()` copies partial or full elements to userspace while tracking `consumed_len`.
- Lifecycle: `bpf_prog_stream_init()` initializes both stdout/stderr streams in `prog->aux`, and `bpf_prog_stream_free()` frees pending log and backlog elements.

BPF-facing interfaces are `bpf_stream_vprintk()` and `bpf_stream_print_stack()`. `bpf_stream_vprintk()` validates the stream ID and argument blob, uses `bpf_bprintf_prepare()`/`bstr_printf()` to format into bounded buffers, and appends the result to the target stream. `bpf_stream_print_stack()` uses staged logging (`bpf_stream_stage`) plus `bpf_stream_dump_stack()` to emit a formatted stack trace. The staging API (`bpf_stream_stage_init`, `bpf_stream_stage_printk`, `bpf_stream_stage_commit`, `bpf_stream_stage_free`) batches multiple fragments and charges capacity only once at commit time.

Dependencies include BPF formatting buffers, `kmalloc_nolock`/`kfree_nolock`, linked-list primitives, mutexes, userspace copy helpers, and BPF symbol/line lookup (`bpf_prog_ksym_find`, `bpf_prog_get_file_line`) during stack dumps. Integration role is as a debugging/reporting transport; `rqspinlock.c` visibly depends on it for lock-violation diagnostics.

Risks are capacity accounting and partial-consume behavior. `bpf_stream_push_str()` reserves capacity before insertion, so failures after reservation would matter; here the lower-level push only fails on allocation and returns immediately, so review capacity leak scenarios carefully. The code also relies on the mutex/backlog split to preserve read order while accepting lockless producers. Study notes: track the difference between direct stream writes and staged writes; the latter is the safer path for multi-line atomic diagnostics.
