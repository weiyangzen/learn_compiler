# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p2.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p2.s`
Positive corpus for SVE2.2-style predicated unary/convert operations (`abs`, `bfcvt`, `cls`, `clz`, `compact`, `expand`, `fcvt*`, `firstp/lastp`, rounding ops, `revd`, sign/zero extends, etc.). The file stresses widespread `/z` and `/m` predicate semantics plus feature interactions noted in comments, so it is mainly integration coverage for many newly generalized opcodes.
