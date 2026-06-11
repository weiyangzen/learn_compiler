# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic32.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic32.s`
32-bit SPARC PIC/shared TLS stress test, broader than the “bin” variant because it references executable locals, hidden locals, and hidden external vars (`sH*`). Function `fn1` covers GD, GD->IE, GD->LE, LD for local/hidden/external-hidden symbols, IE for all visibility classes, and direct `%g7` loads/stores. Integration role is full Solaris-style PIC TLS relaxation coverage. Risk/study: this is one of the richest relocation corpus files in the subset.
