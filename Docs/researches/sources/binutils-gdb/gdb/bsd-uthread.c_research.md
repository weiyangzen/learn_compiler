# Research: sources/binutils-gdb/gdb/bsd-uthread.c

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/bsd-uthread.c`
- Purpose: Adds a thread-stratum target that maps BSD user-level thread library state onto GDB threads.
- Important symbols/configuration:
  - `bsd_uthread_target` overrides thread-layer operations: fetch/store registers, wait/resume, thread liveness, thread list refresh, extra thread info, PID formatting, close, and mourn.
  - Per-architecture registry `bsd_uthread_ops` stores callbacks `supply_uthread` and `collect_uthread`.
  - Activation looks up thread-library symbols/offsets: `_thread_run`, `_thread_list`, `_thread_state_offset`, `_thread_next_offset`, `_thread_ctx_offset`.
  - Magic/state constants: `BSD_UTHREAD_PTHREAD_MAGIC`, `BSD_UTHREAD_PS_RUNNING`, `BSD_UTHREAD_PS_DEAD`.
  - Observers activate/deactivate the layer on inferior creation and solib load/unload.
- Dependencies:
  - Uses inferior/thread APIs, symbol lookup (`lookup_minimal_symbol`), solib observers, register caches, and typed memory reads.
  - Depends on thread-library ABI conventions exported as symbols in supported shared libs (`/usr/lib/libc_r.so`, `/usr/lib/libpthread.so`).
- Integration role:
  - Sits above the process target and rewrites GDB’s thread model to surface user threads, including inactive-thread register reconstruction from saved contexts in memory.
  - Updates `ptid` to encode user-thread address in `tid()`.
- Risks:
  - ABI coupling is strong: field offsets and symbol names come from the thread library image and must match memory layout exactly.
  - Several operations temporarily overwrite `inferior_ptid`; correctness relies on scoped restoration.
  - The code explicitly notes a static-link/startup hazard where `_thread_run` may be read from the wrong image before exec.
  - Activation is global-ish (`bsd_uthread_active`, cached addresses/offsets), so per-inferior nuances are limited.
- Study notes:
  - The key split is active thread vs inactive thread: active threads delegate to the lower target, inactive threads use saved context plus arch callbacks.
  - `wait` and `update_thread_list` are the places where raw library state becomes GDB-visible threads.
