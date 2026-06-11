# Research: sources/bpf-next/fs/nls/nls_cp775.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp775.c`
- Purpose: NLS module for Baltic Rim codepage 775 with Baltic/Latvian/Lithuanian letter coverage and DOS pseudographics.
- Important symbols: `charset2uni` includes many Baltic letters (`U+0100`-`U+017E`) and punctuation like smart quotes; reverse lookup is spread across `page00/page01/page20/page22/page25`; `charset2lower`/`charset2upper` are customized for Baltic pairs; `table.charset = "cp775"`.
- Dependencies/integration: standard kernel NLS module lifecycle via `register_nls()` and module metadata.
- Risks: many reverse tables are sparse and non-obvious, so missing exact mappings are expected; case tables contain some nontrivial pairings and a few `0x00` entries in upper/lower arrays, which means some bytes have no case partner encoded.
- Study notes: this file is a good example of NLS modules carrying locale-specific punctuation and casing, not just alphabetic conversion.
