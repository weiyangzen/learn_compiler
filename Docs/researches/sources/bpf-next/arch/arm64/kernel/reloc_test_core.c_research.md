# Research: sources/bpf-next/arch/arm64/kernel/reloc_test_core.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/reloc_test_core.c`
Purpose: module-based relocation self-test harness. Key symbols: absolute-value assembler-defined symbols, function declarations implemented in assembly, `funcs[]` expectation table, and `reloc_test_init()`. Dependencies: module init/exit and the paired assembly file. Integration: exercises assembler/linker/runtime handling for ABS/MOVW/ADR/ADRP/PREL relocation classes against expected addresses/values. Risks/study notes: failures are only logged, not fatal; the test intentionally mixes absolute and relative forms, including a far `adrp` against `memstart_addr`.
