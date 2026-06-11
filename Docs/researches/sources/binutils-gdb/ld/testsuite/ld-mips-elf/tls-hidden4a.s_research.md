# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden4a.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden4a.s`
Like `3a` but also emits 0x3000 `%got(undefa@)` loads to heavily consume GOT space. Purpose is stressing hidden TLS entries under large GOT pressure. Study interaction between ordinary GOT and TLS GOT slots.
