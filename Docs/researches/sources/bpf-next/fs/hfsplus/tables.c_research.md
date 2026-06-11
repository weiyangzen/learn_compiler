# Research: sources/bpf-next/fs/hfsplus/tables.c

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/tables.c`
- Pure data file containing the Unicode normalization/case-fold machinery used by HFS+ name comparison and conversion.
- Important symbols: `hfsplus_case_fold_table[]`, `hfsplus_decompose_table[]`, `hfsplus_compose_table[]`; these encode Apple/HFS+ case folding and decomposition/composition mappings, including Hangul and many script-specific combinations.
- Dependencies/integration: consumed by `unicode.c` for case-insensitive compare, decomposition, recomposition, hashing, and Linux/HFS+ filename translation.
- Risks/study notes: this is effectively a binary data asset in C source form; correctness is table-driven, so off-by-one/index corruption would be catastrophic and hard to debug. Large static arrays also make review difficult; practical study should focus on lookup patterns in `unicode.c` rather than line-by-line table contents.
