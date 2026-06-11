# Research: sources/bpf-next/arch/riscv/lib/strrchr.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/strrchr.S`
- Purpose and integration: simple bytewise `strrchr` that keeps the last seen matching pointer while scanning to NUL.
- Key symbols/config/deps/risks: returns the final match or `0`; `c` is masked to 8 bits. The implementation is straightforward but ABI-visible through `EXPORT_SYMBOL`.
