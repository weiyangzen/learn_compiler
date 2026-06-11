# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbinpic32.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbinpic32.s`
Large 32-bit SPARC PIC/shared TLS transformation test with dense `.tdata` layout and 4K alignment to force predictable GOT/text placement. Function `fn2` exercises GD->IE for external vars, GD->LE for executable globals/locals/hidden vars, LD->LE with `%tldm`/`%tldo`, IE and IE->LE including direct `%g7` accesses. Integration is broad linker relaxation and relocation correctness under PIC. Risk/study: comments are essential; the forced page alignment exists to stabilize relocation ranges and addresses.
