# Research: sources/bpf-next/fs/nls/nls_iso8859-5.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_iso8859-5.c`
Single-byte `iso8859-5` (Cyrillic) module, with `charset2uni` covering Cyrillic blocks, reverse tables `page00/page04/page21`, and per-byte upper/lower tables. It integrates as a self-contained NLS backend registered via `register_nls()`. Important details are the Cyrillic mappings in `page04` and special `U+2116` reverse entry in `page21`. Risks/study notes: exact mapping only; case conversion is byte-table-driven and therefore efficient but charset-specific; like peer modules, NUL is not round-trippable.
