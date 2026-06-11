# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf.h

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf.h`
Purpose: shared Python stack unwinder/perf-event implementation. It defines PID/thread/frame/symbol/event structs, maps for per-pid config, symbol interning, stats, perf output, and stack traces, helper readers like `get_thread_state()`/`get_frame_data()`, optional `bpf_loop` path, and core `__on_event()` that resolves Python frames and emits `Event`. Dependencies include CPython offset config from userspace, raw tracepoint context, user-memory reads, and compile-time feature macros (`USE_BPF_LOOP`, `SUBPROGS`, `GLOBAL_FUNC`, iterator/unroll modes); risks are architecture/runtime offset sensitivity and large loop/unroll pressure.
