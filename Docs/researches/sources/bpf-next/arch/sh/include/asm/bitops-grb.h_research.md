# Research: sources/bpf-next/arch/sh/include/asm/bitops-grb.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/bitops-grb.h`
Purpose: GUSA-rb implementation of atomic bit operations. Key symbols: `set_bit`, `clear_bit`, `change_bit`, `test_and_*` implemented with the same special r15/r0 sequence style as `atomic-grb.h`. Risks/study notes: relies on restartable sequence semantics instead of locks/LLSC; includes generic non-atomic helpers afterward.
