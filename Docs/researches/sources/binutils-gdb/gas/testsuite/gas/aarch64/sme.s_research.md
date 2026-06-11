# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme.s`
Baseline SME instruction coverage file for classic SME rather than SME2: add-to-ZA ops (`addha`, `addva`), multiply-outer-product families, register aliases via `.req`, and scalar-vector-length ops (`addspl`, `addsvl`, `rdsvl`). Important symbols are the representative mnemonics and the alias definitions `foo`, `bar`, `baz`, which verify alias substitution against ZA registers. It integrates as a broad smoke test for multiple assembler subsystems: SME instruction parsing, register aliasing, and immediate range checks on SVL/SPL operations.
