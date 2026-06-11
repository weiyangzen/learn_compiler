# Research: sources/bpf-next/fs/nls/nls_cp874.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp874.c`
- Purpose: NLS module for Thai CP874/TIS-620.
- Important symbols: `charset2uni` maps Thai letters/digits in `0xA1`-`0xFB`, with some Windows-style punctuation in `0x80`-`0x97`; reverse lookup uses `page00/page0e/page20`; `table.charset = "cp874"` and `.alias = "tis-620"`; `MODULE_ALIAS_NLS(tis-620)` exposes the alternate name.
- Dependencies/integration: standard NLS registration, plus aliasing so kernel users can request either `"cp874"` or `"tis-620"`.
- Risks: many high bytes are intentionally unmapped (`0x0000`), so invalid-byte rejection is common; `charset2lower/upper` are effectively identity for Thai because there is no case, so filesystem casefolding behavior is minimal; exact-only mapping again ignores Unicode normalization nuances for Thai combining marks.
- Study notes: this is the only file here with an explicit charset alias, and the reverse lookup is notably simple because Thai coverage fits mostly in Unicode page `0x0E`.
