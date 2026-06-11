# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-m.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-m.s`
Purpose: generated IA-64 memory/system opcode fixture, extended with SDM 2.1 cases like `cmp8xchg16`, `ld16`, `st16`, and `hint.m`. Dependencies/integration: validates assembler parsing for addressing modes, cache/prefetch hints, acquire/release suffixes, special-register operands like `ar.csd`/`ar.ccv`, explicit bundle templates around privileged ops, and system-management instructions. Risks/study notes: bundle placement around `alloc`, `itc.*`, `ptc.*` matters; many cases are encoding-sensitive rather than semantically meaningful.
