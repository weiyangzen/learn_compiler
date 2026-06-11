# Research: sources/binutils-gdb/gas/testsuite/gas/i386/evex-no-scale.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-no-scale.s`
- Purpose: checks EVEX memory operands that omit an explicit scale and validates special index-register handling for `riz/eiz` and absolute/PC-relative forms.
- Important symbols/config: `.allow_index_reg`, `.struct`, `inc %eax`, `.equiv is_64bit, . > 1`, conditional `.if is_64bit` / `.if !is_64bit`, and `addr16`.
- Dependencies/integration: targets GAS expression evaluation plus address parser behavior across 32-bit and 64-bit assembly states using the same source.
- Risks/study notes: the `is_64bit` trick is compact but non-obvious; the test is narrow and focused on addressing syntax rather than EVEX opcode variety.
