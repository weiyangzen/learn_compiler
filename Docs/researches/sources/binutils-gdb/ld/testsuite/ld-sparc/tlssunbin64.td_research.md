# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin64.td

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin64.td`
Expectation file for `tlssunbin64.s`, checking final `.tdata` contents. Purpose is confirming 64-bit Solaris-style TLS layout after link. Study note: unlike the 32-bit `.td`, this one shows only final contiguous TLS data, making layout easier to read.
