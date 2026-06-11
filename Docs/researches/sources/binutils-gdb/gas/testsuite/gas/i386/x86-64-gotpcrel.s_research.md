# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gotpcrel.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gotpcrel.s`
Purpose: broad test of `@GOTPCREL` usage across immediate, memory, call/jmp indirection, syntax modes, and extended register names.

Important symbols/configuration: `.text`, `_start`; AT&T, Intel, then AT&T again with registers like `%r16/%r20/%r22/%r28`, then Intel equivalents. It covers immediate `movq $foo@GOTPCREL`, bare memory references, RIP-relative and non-RIP-relative memory forms, and indirect `call`/`jmp`.

Dependencies: depends on x86-64 ELF relocation parsing, Intel `offset foo@gotpcrel` spelling, nonstandard extended GPR names accepted by GAS, and branch-indirect syntax.

Integration role: main relocation syntax corpus for GOTPCREL handling in this testsuite subset.

Risks: some forms are odd or intentionally invalid on real hardware register sets, so this likely targets GAS register-extension features as well as relocation syntax. Without expected diagnostics/output, it is unclear which dimensions are primary.

Study notes: the file is valuable for seeing every textual way GAS accepts a GOTPCREL reference, especially the contrast between RIP-relative memory and immediate-offset forms.
