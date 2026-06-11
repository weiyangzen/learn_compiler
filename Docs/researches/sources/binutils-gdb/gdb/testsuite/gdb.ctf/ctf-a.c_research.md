# Research: sources/binutils-gdb/gdb/testsuite/gdb.ctf/ctf-a.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ctf/ctf-a.c`
Purpose: one TU in a three-header/three-source cyclic graph for CTF. It includes [`ctf-a.h`](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/testsuite/gdb.ctf/ctf-a.h), keeps static `struct A a`, and calls extern `foo()` and `bar()`. Study note: runtime only wires the graph together; the type cycle lives across headers.
