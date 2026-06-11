# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/fileio.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/fileio.c`
Purpose: broad remote file-I/O syscall test driver covering `open/read/write/lseek/close/stat/fstat/isatty/system/rename/unlink/time`. Key symbols/config: many `test_*` functions, `stop()` breakpoint hook between subtests, `OUTDIR` macro, helper `strerrno`, global command buffers `sys`/`name`, `null_str` to avoid `-Wnonnull`. Dependencies/integration: filesystem state and permissions must be staged by the testsuite. Risks/study notes: ordering matters because some tests create prerequisites for later ones; behavior is OS-dependent in places (`ENOTEMPTY` vs `EEXIST`, shell availability, permissions).
