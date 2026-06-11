# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv9_1.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv9_1.s`
Positive architecture-gating probe for `.arch armv9.1-a`, checking acceptance of `sb`, SVE2.1-like `rshrnb`/`bfcvt`, and `smmla`. It integrates as a coarse version-level feature bundle test; risk is that the exact feature membership must track architecture release tables.
