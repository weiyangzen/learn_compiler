# Research: sources/bpf-next/arch/sh/include/asm/bitops-llsc.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/bitops-llsc.h`
Purpose: SH-4A bit operations built on `movli.l`/`movco.l`. Key symbols: `set_bit`, `clear_bit`, `change_bit`, `test_and_*`. Dependencies/integration: selected by `bitops.h` for SH4A. Study note: clear/change test variants add `synco` after success.
