# Research: sources/bpf-next/fs/nls/nls_cp852.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp852.c`
- Purpose: NLS module for Central/Eastern European codepage 852.
- Important symbols: `charset2uni` carries Czech/Polish/Slovak/Hungarian/Romanian letters and combining-like diacritic code points (`U+02D8`, `U+02DB`, etc.); reverse mapping spans `page00/page01/page02/page25`; `table.charset = "cp852"`.
- Dependencies/integration: same NLS registration path; consumers request `"cp852"`.
- Risks: `page02` shows this encoding needs more than Latin-1 pages for reverse lookup, increasing maintenance complexity; exact-only lookup means Unicode normalization differences won’t round-trip.
- Study notes: this file is a good reference for how sparse page tables scale to more extended Latin blocks without changing runtime logic.
