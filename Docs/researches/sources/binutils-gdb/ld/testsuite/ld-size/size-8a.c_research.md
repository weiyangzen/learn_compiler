# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-8a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-8a.c`
TLS direct-address size test. It verifies `(long)&size_of_bar == 10` and `bar[1] == 20` after mutation. Integration combines TLS runtime access and direct `@SIZE` symbol addressing. Risk/study: useful for checking that size aliases for TLS do not require thread access machinery.
