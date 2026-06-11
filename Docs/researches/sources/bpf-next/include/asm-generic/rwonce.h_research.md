# Research: sources/bpf-next/include/asm-generic/rwonce.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/rwonce.h`
- Purpose: generic `READ_ONCE`/`WRITE_ONCE` semantics and nocheck variants.
- Key symbols: `compiletime_assert_rwonce_type`, `__READ_ONCE`, `READ_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, `read_word_at_a_time`.
- Dependencies/integration: depends on compiler type helpers and KASAN/KCSAN checks; foundational for low-level concurrency code.
- Risks/study notes: supported sizes are restricted to native words or `long long`; `__READ_ONCE` may tear, while `READ_ONCE` only constrains compiler behavior, not full memory ordering.
