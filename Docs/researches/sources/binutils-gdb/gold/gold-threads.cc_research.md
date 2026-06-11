# Research: sources/binutils-gdb/gold/gold-threads.cc

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/gold-threads.cc`
- Purpose: runtime-selectable threading substrate for gold, abstracting locks, condition variables, and one-time initialization for threaded and non-threaded builds.
- Important symbols/configuration: `ENABLE_THREADS`; `Lock_impl_nothreads`, `Lock_impl_threads`, `Condvar_impl_nothreads`, `Condvar_impl_threads`, `Once`, `Initialize_lock`; optional fast path with `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_4`.
- Dependencies: `pthread` APIs when enabled; global `parameters->options().threads()` decides runtime behavior; error reporting via `gold_fatal`.
- Integration role: lets the same codebase operate either single-threaded or multi-threaded without littering the linker with direct pthread conditionals.
- Risks: `Once::run_once` uses global `once_pointer`/`once_arg` plus a mutex because `pthread_once` cannot take parameters; correctness depends on strict serialization. Non-threaded lock/condvar implementations assert usage rather than emulate blocking semantics. There is a typo in an error string (`pthead_mutexattr_init`).
- Study notes: `Initialize_lock::initialize()` defers actual lock allocation until options are parsed, because the concrete lock implementation depends on `--threads`.
