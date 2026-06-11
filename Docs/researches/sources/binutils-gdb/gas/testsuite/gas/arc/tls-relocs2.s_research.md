# Research: sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs2.s`
Purpose: TLS local-symbol resolution with large offset/short form. Important symbols/config: `add_s r0,r0,@palette@dtpoff@.tbss+2048`, local `.tbss` symbol `palette`. Dependencies: assembler resolution of local TLS symbol plus range handling in short form. Integration role: checks whether assembler can resolve and fit a section-local TLS offset with addend. Risks/study: boundary-like `+2048` is intentional.
