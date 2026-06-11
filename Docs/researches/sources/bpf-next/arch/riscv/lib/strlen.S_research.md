# Research: sources/bpf-next/arch/riscv/lib/strlen.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/strlen.S`
- Purpose and integration: `strlen` with bytewise fallback and ZBB optimized scanning.
- Key symbols/config/deps/risks: ZBB path uses `orc.b` plus `ctz/clz` depending on endianness to find the first NUL within a word. Study the first-word alignment handling because it shifts away irrelevant prefix bytes rather than pre-copying them.
