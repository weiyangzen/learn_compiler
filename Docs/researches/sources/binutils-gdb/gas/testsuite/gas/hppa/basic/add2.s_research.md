# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/add2.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/add2.s`
PA 2.0 extension of add-family coverage, primarily the `*` completer syntax and combinations with `l`, `tsv`, and `dc`, plus the PR gas/11395 regression note checking unconditional 32/64-bit `add` assembly. `.LEVEL 2.0` is the key switch, and the file’s role is to catch PA2-specific completer parsing/encoding regressions; risk is that only two explicit regression lines target the cited bug.
