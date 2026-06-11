# Research: sources/bpf-next/fs/nls/nls_cp866.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp866.c`
- Purpose: NLS module for Russian/Cyrillic codepage 866.
- Important symbols: `charset2uni` groups uppercase Cyrillic at `0x80`-`0x9f`, lowercase at `0xa0` and `0xe0` ranges, plus `Ё/ё/Є/є/Ї/ї/Ў/ў`; reverse lookup mainly lives in `page04`, with extra `page21/page22/page25`; `table.charset = "cp866"`.
- Dependencies/integration: standard NLS registration as `"cp866"`.
- Risks: split lowercase ranges make case tables and reverse mappings less intuitive than pure contiguous alphabets; exact-only Unicode mapping means alternate Cyrillic compatibility forms do not encode.
- Study notes: cp866 is cleaner than cp855 for Russian-centric data because the byte layout is more regular and easier to reason about.
