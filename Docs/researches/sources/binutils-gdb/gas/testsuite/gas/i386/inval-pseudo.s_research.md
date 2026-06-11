# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-pseudo.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-pseudo.s`
Purpose: negative test for pseudo-prefixes like `{disp16}`/`{disp32}` on unsupported instructions or modes. Important symbols/config: `.code16` transition, prefixed `nop`, `movb`, `jmp`; integration role: validates that encoding-hint pseudos are not blindly accepted; risks/study notes: failures here are about pseudo-op applicability, not instruction semantics.
