# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/enqcmd.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/enqcmd.s`
Purpose: x32/ILP32 coverage for 64-bit `enqcmd`/`enqcmds` operand forms in both syntaxes. Important symbols/config: `_start`, RIP/EIP-relative addressing, absolute symbol/immediate addressing, `.intel_syntax noprefix`; integration role: tests mixed 32/64-bit register/address acceptance in x32 mode; risks/study notes: watch the deliberate contrasts between `%rcx`/`%ecx` and `%rip`/`%eip`, which are the core ABI-sensitive cases.
