# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/gotop-hidden.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/gotop-hidden.c`
C harness for the SPARC hidden-GOT tests. It defines hidden `var = 0xdeadbeef`, calls `foo()`, and prints `PASS` if the returned value matches `var`. Integration is behavioral verification of the assembly helper’s addressing logic. Study note: the hidden attribute is critical because the test is about hidden-symbol GOT handling.
