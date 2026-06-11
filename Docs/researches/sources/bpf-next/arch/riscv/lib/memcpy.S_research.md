# Research: sources/bpf-next/arch/riscv/lib/memcpy.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/memcpy.S`
- Purpose and integration: optimized `memcpy` with small-copy byte path, aligned bulk register-copy path, and tail handling.
- Key symbols/config/deps/risks: it requires matching low-order alignment between src/dst for the large word-copy path and unrolls 16 register-width transfers per iteration. Study the overlap assumption: this is plain `memcpy`, not overlap-safe.
