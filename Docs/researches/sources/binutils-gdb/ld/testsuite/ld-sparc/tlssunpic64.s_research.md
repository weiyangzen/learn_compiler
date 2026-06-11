# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic64.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic64.s`
64-bit SPARC PIC/shared TLS counterpart to `tlssunpic32.s`. Same model coverage, now using 64-bit data accesses and return convention. Integration is complete relaxation coverage under 64-bit shared PIC. Risk/study: the mixed `ldx`/`ld`/`stx` operations show that data width under direct `%g7` access is part of the test surface too.
