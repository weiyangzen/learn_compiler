# Research: sources/binutils-gdb/gas/testsuite/gas/i386/lea64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/lea64.s`
Purpose: 64-bit counterpart to `lea.s`, covering RIP/RIZ, mixed 32/64-bit sources and destinations, operand-size/address-size interactions, and large displacements. Important symbols/config: `start`, `.allow_index_reg`, `sym`, `addr32`; integration role: verifies x86-64-specific `lea` parsing and encoding; risks/study notes: the many cross-width combinations are the main educational content, especially `%eax`-addressed forms targeting `%rax/%rcx`.
