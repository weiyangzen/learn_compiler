# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-arch-disasm-style.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-arch-disasm-style.c`
Newer Python architecture/disassembly-style target. `global_var` is modified repeatedly in `main` and `worker_func` to ensure more than 10 instructions and a nontrivial disassembly stream. No external dependencies. Integration role is giving `gdb.Architecture`/disassembly-style Python tests something stable to inspect.
