# Research: sources/binutils-gdb/gas/testsuite/gas/i386/pseudos.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/pseudos.s`
Purpose: positive test for encoding pseudo-prefixes and operand-role pseudos (`{vex}`, `{vex2}`, `{vex3}`, `{evex}`, `{disp8}`, `{disp16}`, `{disp32}`, `{load}`, `{store}`, `{noimm8s}`). Important symbols/config: `_start`, syntax switch, loops over mnemonic classes, many memory/register permutations; integration role: comprehensive coverage of GAS’s pseudo-encoding directive language; risks/study notes: this is the reference file for pseudo-prefix semantics and is especially relevant to tooling that depends on exact encoding selection.
