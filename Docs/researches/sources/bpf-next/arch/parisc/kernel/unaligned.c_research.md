# Research: sources/bpf-next/arch/parisc/kernel/unaligned.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/unaligned.c`
- Purpose/integration: Software emulator for unaligned memory accesses, decoding many PA-RISC integer and FP load/store forms and replaying them with fault recovery.
- Key symbols/deps/risks/study notes: `handle_unaligned()`, `check_unaligned()`, and helpers like `emulate_ldh/ldw/ldd/sth/stw/std` depend on inline assembly, exception tables, perf accounting, and signal delivery. Study the opcode masks and post-modify base updates carefully; risk is high because partial opcode coverage or a decode mistake silently corrupts architectural state, especially across 32/64-bit and FP cases.
