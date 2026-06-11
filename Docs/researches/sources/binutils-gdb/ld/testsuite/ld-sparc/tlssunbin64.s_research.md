# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin64.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin64.s`
64-bit SPARC Solaris-style TLS executable/shared test. It mirrors the 32-bit file but uses 64-bit GOT construction (`%hh/%hm/%lm/%lo`) and `ldx` for IE loads. Integration covers the same IE->LE and direct-`%g7` transformations in 64-bit mode. Risk/study: GOT base synthesis is more complex here and worth comparing with 32-bit.
