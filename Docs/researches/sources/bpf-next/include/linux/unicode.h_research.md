# Research: sources/bpf-next/include/linux/unicode.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/unicode.h`
Purpose: kernel Unicode normalization/casefolding interface, primarily for filesystems needing canonical UTF-8 handling. Important symbols: version packing macros (`UNICODE_AGE`, `UTF8_LATEST`), version extractors, normalization enum (`UTF8_NFDI`, `UTF8_NFDICF`), `struct unicode_map`, and UTF-8 APIs for validation, compare, normalize, casefold, hashing, loading, and version parsing. Dependencies include `qstr`/dcache and hidden `utf8data` tables; the integration role is filesystem-facing string normalization with versioned tables. Study note/risk: behavior is table-version dependent, and callers must distinguish plain compare, case-insensitive compare, and pre-folded compare paths.
