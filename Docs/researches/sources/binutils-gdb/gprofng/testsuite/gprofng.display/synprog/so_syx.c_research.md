# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/so_syx.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/so_syx.c`
Second shared object variant mirroring `so_syn.c` but exporting `sx_cputime()`/`sx_init()` and `sx_burncpu()`. Its role is to give the harness a separate DSO name/symbol pair for alternate load/unload behavior; risks and study notes match `so_syn.c`, especially the intentional leak and constructor logging.
