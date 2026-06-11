# Research: sources/binutils-gdb/gas/testsuite/gas/i386/movx64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/movx64.s`
Purpose: 64-bit superset of `movx32.s`, adding `%rax/%rcx` destinations and 64-bit-specific aliases like `movsxd`, `movsbq`, `movswq`, `movslq`, `movzbq`, `movzwq`. Important symbols/config: labels `movsx` and `movzx`; integration role: large-scale semantic matrix for sign/zero-extension alias parsing in x86-64 mode; risks/study notes: useful for understanding which legacy aliases GAS accepts even when Intel/AMD docs prefer fewer forms.
