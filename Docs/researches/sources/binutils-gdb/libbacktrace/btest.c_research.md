# Research: sources/binutils-gdb/libbacktrace/btest.c

Source group: `group-000508-9c2c02494b73`
Grouped report: `Docs/researches/groups/group-000508-9c2c02494b73_research.md`

## `sources/binutils-gdb/libbacktrace/btest.c`
- Main black-box API test for libbacktrace. It exercises `backtrace_full`, `backtrace_simple`, `backtrace_pcinfo`, and `backtrace_syminfo` across non-inlined frames, inlined frames, and global-variable lookup.
- Important symbols come from `testlib.h`: global `state`/`failures`, structs `info`, `bdata`, `sdata`, `symdata`, and callbacks/check helpers such as `callback_one`, `callback_two`, `callback_three`, `error_callback_*`, and `check`. The file itself focuses on orchestration and assertions rather than helper definitions.
- `test1`/`test2` validate `backtrace_full` against expected function names and source line numbers for noinline and force-inline call chains. `test3`/`test4` validate `backtrace_simple` by collecting PCs, then resolving them later through `backtrace_pcinfo`; `test3` also checks `backtrace_syminfo` for functions. `test5` checks variable symbol lookup against `global`.
- Integration role: compiled in many variants by `Makefile.in` (`btest`, `b2test`, `b3test`, `ctest*`, `dwarf5*`, `btest_lto`, alloc variants). This single source is reused to validate multiple debug formats/compression/build-id/minidebug scenarios via different compiler/linker flags and post-link transformations.
- Additional runtime hygiene: `check_available_files` snapshots descriptors `3..9`, and `check_open_files` ensures tests do not leak newly opened fds. That makes this file also a resource-leak test for backend loaders.
- Risks/study notes: expectations rely on compiler attributes such as `noinline`, `noclone`, and `always_inline`, but comments already account for GCC cloning by using `strncmp` for symbol names. Source-line assertions are sensitive to code motion, so minor edits change test baselines.
