# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-promoted-bad.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-promoted-bad.s`
Handcrafted illegal EVEX-promoted encodings for APX features, including wrong `pp/mm/U/L/z/aaa/b/ND/nf`, bad `{evex}` unary encoding, illegal `pop2`, and malformed `ccmps`; role is low-level prefix/field validation; risk is raw-byte tests becoming stale if encoding rules evolve.
