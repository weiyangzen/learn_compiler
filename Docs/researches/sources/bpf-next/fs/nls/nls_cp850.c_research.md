# Research: sources/bpf-next/fs/nls/nls_cp850.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp850.c`
- Purpose: NLS module for Western European codepage 850.
- Important symbols: `charset2uni` covers Western European accented letters, box-drawing, and symbols; reverse tables use `page00/page01/page20/page25`; `charset2lower`/`charset2upper` implement locale-aware-ish byte-level casing; `table.charset = "cp850"`.
- Dependencies/integration: registers as `"cp850"` through the generic NLS subsystem.
- Risks: reverse mappings are exact only, so compatibility forms and decomposed Unicode won’t encode; some case entries map to `0x00` or asymmetric partners; byte `0x00` still fails `char2uni()`.
- Study notes: cp850 and cp437 are structurally similar, but cp850 reallocates high bytes toward Western European letters and fewer DOS-specific symbols.
