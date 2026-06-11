# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-1-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-1-invalid.s`
Large negative suite for SME2 `mov`/`mova` transfers between ZA tiles/slices and Z register tuples. It targets wrong tuple sizes, wrong ZA slice names (`za0h`, `za1v`, etc.), illegal W selector registers/ranges, bad slice ranges like `0:1`/`0:3`, and invalid `vgx2`/`vgx4` annotations. Integration role is strict operand-validation coverage for the many slice-addressing grammars; study note: this file documents the constraint surface more clearly than the positive companion.
