# Research: sources/binutils-gdb/gas/testsuite/gas/i386/fpu.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/fpu.s`
- Purpose: architecture-gating test for old x87 environment instructions.
- Important symbols/config: `.intel_syntax noprefix`, `.arch generic32`, then `.arch .287`, `.arch .no287`, `.arch .387`; mnemonics `fneni` and `fnsetpm`.
- Dependencies/integration: checks that GAS honors `.arch` state changes and enables/disables legacy FPU instructions appropriately.
- Risks/study notes: compact but semantically important; useful for understanding that parser legality can depend on current architecture mode, not just syntax.
