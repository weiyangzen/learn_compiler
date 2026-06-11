# Research: sources/bpf-next/fs/nls/nls_cp862.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp862.c`
- Purpose: NLS module for Hebrew codepage 862.
- Important symbols: `charset2uni` maps `0x80`-`0x9a` to Hebrew letters `U+05D0`-`U+05EA`; reverse lookup uses `page00/page01/page03/page05/page20/page22/page23/page25`; `page05` is the key Hebrew reverse table; `table.charset = "cp862"`.
- Dependencies/integration: standard NLS registration as `"cp862"`.
- Risks: no Hebrew-specific case behavior exists, so `charset2lower/upper` are effectively identity for Hebrew bytes; reverse mapping is exact and ignores presentation forms or bidirectional concerns completely.
- Study notes: unlike Arabic cp864, this module maps logical Hebrew letters directly, not shaping/presentation forms.
