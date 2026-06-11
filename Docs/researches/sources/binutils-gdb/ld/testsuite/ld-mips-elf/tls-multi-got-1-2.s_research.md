# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-multi-got-1-2.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-multi-got-1-2.s`
Second half of the multi-GOT TLS pair: same huge symbol generation and TLS reference block, but no TLS definitions. Integration role is making TLS references span multiple large-GOT objects. Risk: duplicated access patterns across objects.
