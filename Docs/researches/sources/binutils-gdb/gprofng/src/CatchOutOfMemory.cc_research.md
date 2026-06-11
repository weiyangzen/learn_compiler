# Research: sources/binutils-gdb/gprofng/src/CatchOutOfMemory.cc

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/CatchOutOfMemory.cc`
- Purpose: installs a process-wide `new` failure handler and wraps `real_main` to exit cleanly on allocation failure.
- Important symbols/config:
  - `out_of_mem()` prints a simple error and exits with status `2`.
  - `catch_out_of_memory()` sets `std::set_new_handler(out_of_mem)`, catches `std::bad_alloc`, then deletes global `theDbeApplication`.
- Dependencies/integration:
  - Depends on `DbeApplication.h` and a global application object managed elsewhere.
- Integration role: top-level crash containment for analyzer executables, ensuring OOM becomes a deterministic exit code.
- Risks:
  - `name` is a global mutable pointer to `argv[0]`.
  - The handler exits immediately rather than unwinding, so normal cleanup is skipped on OOM.
- Study notes: this is intentionally minimal; it treats OOM as unrecoverable process failure rather than a reportable exception.
