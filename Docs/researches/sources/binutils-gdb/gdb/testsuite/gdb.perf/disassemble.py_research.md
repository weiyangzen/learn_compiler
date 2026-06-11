# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/disassemble.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/disassemble.py`
Perftest for disassembly speed. `Disassemble` warms up on `evaluate_subexp_do_call`, then repeatedly disassembles four large internal GDB functions while toggling code cache off/on between measurement groups. Depends on GDB Python API and perftest framework. Study note: function list is hard-coded to stress representative hot paths.
