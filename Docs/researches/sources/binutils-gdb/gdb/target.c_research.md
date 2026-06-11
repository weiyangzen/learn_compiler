# Research: sources/binutils-gdb/gdb/target.c

Source group: `group-000366-61aa37a4be86`
Grouped report: `Docs/researches/groups/group-000366-61aa37a4be86_research.md`

## `sources/binutils-gdb/gdb/target.c`
- Purpose: central implementation of GDB’s target layer dispatch. It manages target stacks/strata, target command registration, memory/register/file I/O wrappers, process control, terminal ownership, permissions, tracing, and default behaviors for `target_ops`.
- Important symbols/configuration:
  - Global controls: `trust_readonly`, `may_write_registers`, `may_write_memory`, `may_insert_breakpoints`, `may_insert_tracepoints`, `may_insert_fast_tracepoints`, `may_stop`, `target_async_permitted`, `target_non_stop_enabled`, `auto_connect_native_target`.
  - Dispatch helpers: many `target_*` free functions delegate to `current_inferior ()->top_target ()`.
  - Stack/state: `target_stack::push/unpush/find_beneath`, `target_ops_ref_policy::decref`, `the_dummy_target`, `the_debug_target`, `the_native_target`.
  - Memory path: `memory_xfer_check_region`, `raw_memory_xfer_partial`, `memory_xfer_partial[_1]`, `target_xfer_partial`, `target_read`, `target_write`, `read_memory_robust`, `simple_verify_memory`.
  - File I/O virtualization: `fileio_fh_t`, `fileio_fhandles`, `target_fileio_*`, `fileio_handles_invalidate_target`.
  - Terminal control: `target_terminal::*`, `target_terminal_is_ours_kind`.
  - CLI/init: `add_target`, `add_deprecated_target_alias`, `INIT_GDB_FILE (target)`.
- Dependencies: tightly coupled to inferior/process/thread state, breakpoint insertion/shadowing, memory regions/cache (`dcache`, `target-dcache`), tracepoints, solib/objfile handling, CLI command system, observers, and generated delegates from `target-delegates-gen.c`.
- Integration role: this is the glue between high-level GDB commands/state machines and backend target implementations. Backends mostly override `target_ops`; the rest of GDB calls the wrappers here.
- Risks:
  - Heavy reliance on `current_inferior ()` and stack delegation means wrong inferior context can misroute operations.
  - Memory transfer logic is layered and stateful: readonly-section bypass, overlays, dcache, breakpoint shadowing, region permissions, and partial xfers interact in subtle ways.
  - Async/non-stop/commit-resume paths contain invariants enforced by `gdb_assert`; backend bugs likely surface here.
  - File I/O handles survive target closure by being invalidated, not removed; callers must tolerate `EIO` after close.
- Study notes:
  - Read this as the executable counterpart to `gdb/target.h`; the header defines the contract, this file defines default orchestration.
  - The most architecture/backend-sensitive parts are TLS translation, wait/resume, memory xfer, and breakpoint/watchpoint handling.
  - `TARGET_OBJECT_MEMORY` vs `TARGET_OBJECT_RAW_MEMORY` is a key distinction: the former applies GDB policy/caching/breakpoint masking, the latter bypasses most of it.
