# Research: sources/bpf-next/arch/riscv/lib/strnlen.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/strnlen.S`
- Purpose and integration: bounded string length with bytewise and ZBB optimized implementations.
- Key symbols/config/deps/risks: ZBB path mirrors `strlen` but caps the result with `minu(..., maxlen)` and explicitly handles `maxlen == 0`. Study the first-chunk accounting and limit clamping, since both early NUL and maxlen exhaustion are valid exits.
