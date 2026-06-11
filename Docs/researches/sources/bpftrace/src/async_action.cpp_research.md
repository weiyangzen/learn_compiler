# Research: sources/bpftrace/src/async_action.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/async_action.cpp`
- Purpose: host-side handlers for async events emitted by BPF programs.
- Important symbols: helper `prepare_args()`, methods on `AsyncHandlers`: `exit`, `join`, `time`, `runtime_error`, `print_non_map`, `print_map`, `zero_map`, `clear_map`, `skboutput`, `syscall`, `cat`, `printf`.
- Dependencies: `AsyncEvent::*` layouts, `OpaqueValue`, output formatting (`format()`), runtime `BPFtrace` resources, safe mode, filesystem/system execution helpers.
- Integration role: decodes perf/ringbuf payloads into high-level output or side effects after BPF execution.
- Risks:
  - `syscall()` shells out via `sh -c`; guarded by `safe_mode_`, but still a major escape hatch.
  - `time()` ignores `max_strlen` as noted in comment.
  - Event decoding is layout-sensitive; mismatches with `async_event_types.h` or codegen would corrupt runtime behavior.
