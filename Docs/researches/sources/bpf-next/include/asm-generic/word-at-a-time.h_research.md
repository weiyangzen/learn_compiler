# Research: sources/bpf-next/include/asm-generic/word-at-a-time.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/asm-generic/word-at-a-time.h`
Purpose: architecture-generic word-parallel zero-byte detection primitives used by string/memory scanning code. Key symbols/config: endian-specific `struct word_at_a_time`, `WORD_AT_A_TIME_CONSTANTS`, `has_zero()`, `prep_zero_mask()`, `create_zero_mask()`, `find_zero()`, and little-endian byte-count helpers. Dependencies/integration: relies on bitops, word splitting, and byte order; callers typically use this for optimized `strlen`/`strnlen`-style loops. Risks/study notes: behavior differs materially between big- and little-endian paths, especially mask formats; callers must use the whole helper protocol, not mix masks across paths.
