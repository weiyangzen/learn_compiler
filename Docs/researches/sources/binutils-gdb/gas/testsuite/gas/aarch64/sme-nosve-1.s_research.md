# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-nosve-1.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-nosve-1.s`
Tiny negative/feature-gating file with ordinary SVE/SME-looking mnemonics (`abs`, `adclb`, `addha`) intended for a “no SVE” configuration path. The important point is not instruction diversity but that the assembler should reject or gate these when the required architecture extension is absent. It integrates with option/feature tests rather than encoder detail; study note: this is a capability-check sentinel, not an operand-matrix test.
