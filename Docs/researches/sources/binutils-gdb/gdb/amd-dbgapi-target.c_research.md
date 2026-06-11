# Research: sources/binutils-gdb/gdb/amd-dbgapi-target.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/amd-dbgapi-target.c`
- Purpose: full GDB target implementation for AMD GPU debugging through the AMD Debugger API, layered as an `arch_stratum` target alongside CPU/native targets.
- Important symbols/configuration:
  - Target and per-inferior state: `amd_dbgapi_target`, `amd_dbgapi_inferior_info`, `wave_info`, `wave_coordinates`.
  - Async/event pipeline: notifier FD handlers, `amd_dbgapi_async_event_handler`, `process_event_queue`, `process_one_event`, `wait`, `resume`, `stop`, `commit_resumed`.
  - Break/watch handling: `amd_dbgapi_target_breakpoint`, `insert_one_watchpoint`, `insert_initial_watchpoints`, `stopped_by_watchpoint`, `stopped_data_addresses`.
  - Register/memory access: `fetch_registers`, `store_registers`, `xfer_partial`, displaced stepping helpers.
  - Lifecycle/observers: attach/detach functions plus inferior/thread/signal/normal-stop observers.
  - User config: `set/show amdgpu precise-memory`, `set/show debug amd-dbgapi-lib log-level`, `set debug amd-dbgapi`.
- Dependencies: AMD Debugger API C library, AMDGPU arch tdep, GDB event loop/async system, breakpoint subsystem, thread/inferior registries, solib handling, observer framework, target stack, native target presence.
- Integration role: attaches the AMD library to native inferiors, watches runtime load/unload, pushes/unpushes itself dynamically when ROCm debugging becomes available, mirrors GPU waves as synthetic GDB threads (`ptid_is_gpu` convention from the header), and arbitrates between GPU and beneath CPU targets.
- Risks:
  - Correctness depends on careful state bookkeeping across async events, thread deletion, step/stop races, and runtime unload.
  - `ptid` encoding for GPU waves is an admitted convention hack (`lwp==1` with non-init pid); any collision with future ptid semantics would be serious.
  - Many invariants are asserted rather than recovered from; library/target skew or unexpected event ordering can terminate the session.
  - Watchpoint insertion currently rejects reduced-range watchpoints instead of decomposing them, limiting hardware flexibility.
- Study notes: this is a large cross-cutting integration file; the key design is “GPU debugging is opportunistic and per-inferior”, with runtime detection deciding whether the target is active.
