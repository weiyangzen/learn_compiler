# Research: sources/bpf-next/fs/nls/nls_cp861.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp861.c`
- Purpose: NLS module for Icelandic codepage 861.
- Important symbols: `charset2uni` includes Icelandic `Ð/ð`, `Þ/þ`, `Ý/ý` alongside DOS graphics and math symbols; reverse tables use `page00/page01/page03/page20/page22/page23/page25`; `table.charset = "cp861"`.
- Dependencies/integration: registered as `"cp861"` via `register_nls()`.
- Risks: several reverse entries in `page00` are sparse/zero, so Unicode characters outside the exact legacy repertoire fail encode; case tables contain asymmetric or missing uppercase partners for some symbols.
- Study notes: useful comparison with cp865, which targets neighboring Nordic languages but makes different high-byte choices.
