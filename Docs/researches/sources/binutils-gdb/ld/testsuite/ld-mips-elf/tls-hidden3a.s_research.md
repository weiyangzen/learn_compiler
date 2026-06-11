# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden3a.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden3a.s`
Generates four `%gottprel(foo@)` loads without defining the symbols, then large `.tdata` fill. Role is multi-entry GOT/TLS pressure input. Study repeated anonymous-symbol macro expansion.
