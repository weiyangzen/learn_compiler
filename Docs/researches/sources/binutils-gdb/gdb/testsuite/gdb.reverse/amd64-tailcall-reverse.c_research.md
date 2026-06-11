# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/amd64-tailcall-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/amd64-tailcall-reverse.c`
Source counterpart to the tail-call test: `f` calls `g`, both `noinline,noclone`, and `v` transitions through `1 -> 2 -> 3`. Its role is to induce an optimizer-generated sibling call that reverse execution must model correctly; the real ABI-interest lies in the compiled assembly and DWARF.
