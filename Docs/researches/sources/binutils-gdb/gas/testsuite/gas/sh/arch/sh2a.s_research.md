# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a.s`
- Purpose: full SH-2A acceptance list, combining SH-2A integer/control extensions with both single- and double-precision FP features.
- Important symbols/configuration: label `sh2a:`; the only new instructions relative to ancestors are 32-bit displacement FP memory forms: `fmov.d xd4,@(2048,r4)`, `fmov.d @(2048,r5),xd2`, `fmov.s fr2,@(2048,r4)`, and `fmov.s @(2048,r5),fr1`, all flagged `arch_op32`. The inherited body then aggregates the entire SH-2A integer set plus SH-2E and SH-4-like FP sets.
- Dependencies/integration role: this is the broadest generated whitelist in the subset and effectively tests that ancestor composition reconstructs the complete SH-2A feature surface.
- Risks/study notes: because nearly everything is inherited, regressions may come from ancestor-tag edits rather than direct SH-2A entries. The FP 12-bit displacement forms are likely high-value cases for assembler sizing and operand-decoding bugs.
