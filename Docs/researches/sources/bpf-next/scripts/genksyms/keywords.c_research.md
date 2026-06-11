# Research: sources/bpf-next/scripts/genksyms/keywords.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/genksyms/keywords.c`
- Purpose: reserved-word table for the `genksyms` lexer/parser.
- Important symbols: `keywords[]` maps GNU/C keywords and kernel-specific tokens to parser token IDs; `is_reserved_word()` does a linear lookup.
- Coverage: includes GCC spellings (`__attribute__`, `__typeof__`, etc.), C11 `_Static_assert`, x86 segment qualifiers, and `__GENKSYMS_EXPORT_SYMBOL`.
- Integration role: helps tokenize declarations into the reduced type language used for symbol version hashing.
- Risks/study notes: the table is manual. If new language keywords or compiler builtins matter for exported type parsing, this file has to be updated explicitly.
