# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jit-reader-simple-jit.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jit-reader-simple-jit.c`
Minimal JIT-API library fragment. It optionally defines global `spacer` under `SPACER` to shift `__jit_debug_descriptor`’s address, then includes `jit-protocol.h`; integration role is testing simple reader discovery with and without descriptor address shifts.
