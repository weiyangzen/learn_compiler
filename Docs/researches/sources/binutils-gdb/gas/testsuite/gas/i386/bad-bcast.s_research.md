# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bad-bcast.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bad-bcast.s`
Purpose: negative raw-byte test for invalid EVEX broadcast usage. It bypasses mnemonic parsing with `.byte` so the disassembler/validator path must diagnose an illegal 16-bit broadcast with `EVEX.W=1` and invalid `vcvtsi2sd` with `EVEX.b=1`. Integration role is binary-tooling correctness on malformed encodings.
