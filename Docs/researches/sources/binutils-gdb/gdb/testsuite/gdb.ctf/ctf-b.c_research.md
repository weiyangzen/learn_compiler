# Research: sources/binutils-gdb/gdb/testsuite/gdb.ctf/ctf-b.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ctf/ctf-b.c`
Purpose: second TU in the CTF cycle. It includes [`ctf-b.h`](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/testsuite/gdb.ctf/ctf-b.h), keeps static `struct B b`, and returns `b.wombat` from `bar()`. Study note: ensures `struct B` is materialized and callable from `ctf-a.c`.
