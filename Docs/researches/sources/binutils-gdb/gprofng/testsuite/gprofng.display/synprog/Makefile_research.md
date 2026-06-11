# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/Makefile

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/Makefile`
Build script for the `synprog` test executable plus DSOs `so_syn.so` and `so_syx.so`; `SRCS` pulls in `../mttest/gethrtime.c`, links `synprog` with `-Wl,-E -ldl -lrt`, and includes shared test harness rules from `../../lib/Makefile.skel`. Integration-wise it ensures the executable exports symbols needed by dlopened objects and that the experiment target runs `$(COLLECT)` over `./synprog`; risks are hidden dependencies on unseen `Makefile.skel`, runtime reliance on local `./so_*.so` paths, and platform sensitivity of `$(SHAREDOPT)`/`-lrt`.
