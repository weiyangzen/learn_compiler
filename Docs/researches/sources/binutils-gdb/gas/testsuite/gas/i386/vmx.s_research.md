# Research: sources/binutils-gdb/gas/testsuite/gas/i386/vmx.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/vmx.s`
Broad VMX corpus repeated with `.rept 2`, including control instructions plus `vmclear/vmptrld/vmptrst/vmxon/vmread/vmwrite` and a `.code16` switch inside the repetition; role is virtualization opcode coverage across modes and operand forms; risk is repeated mode switching and memory/register operand permutation handling.
