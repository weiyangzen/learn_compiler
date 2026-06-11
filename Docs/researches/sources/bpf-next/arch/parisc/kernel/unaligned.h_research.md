# Research: sources/bpf-next/arch/parisc/kernel/unaligned.h

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/unaligned.h`
- Purpose/integration: Minimal header exposing the unaligned trap handlers to `traps.c`.
- Key symbols/deps/risks/study notes: only declares `handle_unaligned()` and `check_unaligned()`. It is intentionally tiny; the interesting behavior is entirely in `unaligned.c`.
