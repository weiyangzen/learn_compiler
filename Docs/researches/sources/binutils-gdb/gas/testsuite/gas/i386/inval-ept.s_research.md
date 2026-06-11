# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-ept.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-ept.s`
Purpose: negative operand-order/type test for `invept` and `invvpid`. Important symbols/config: AT&T/Intel syntax, memory/register swaps, wrong register classes; integration role: checks strict operand signatures for VMX EPT instructions; risks/study notes: small file, mainly about ensuring GAS does not over-accept mnemonic name matches.
