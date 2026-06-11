# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/var-cmd.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/var-cmd.c`
Large omnibus MI varobj target covering locals, blocks, nested structs/unions, pointers, anonymous members, frozen varobjs, floating varobjs, bitfields, and nested type handling. Important symbols include `simpleton`, `weird_struct`, `_struct_n_pointer`, `anonymous`, `do_*_tests` functions, and many embedded `/*: ... :*/` test directives for varobj creation, update, freezing, type-change, and child enumeration. Depends only on libc and the testsuite parser that consumes inline MI commands. Major study areas are edge-case type layouts, anonymous-field exposure, frozen update semantics, and DWARF-frame-sensitive reevaluation of floating expressions.
