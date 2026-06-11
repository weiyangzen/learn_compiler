# Research: sources/bpf-next/fs/nls/nls_cp864.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp864.c`
- Purpose: NLS module for Arabic codepage 864, including Arabic-Indic digits and Arabic presentation/shaping forms.
- Important symbols: `charset2uni` is unusual: many bytes decode to presentation-form code points (`U+FE..`) rather than base Arabic letters; reverse lookup spans `page00/page03/page06/page22/page25/pagefe`, with `pagefe` handling presentation-form encodes; `table.charset = "cp864"`.
- Dependencies/integration: standard NLS registration under `"cp864"`.
- Risks: this is the most encoding-specific file in the set. Because it stores presentation forms, not abstract letters, interoperability with normalized Unicode Arabic is poor unless the exact `U+FE..` forms are used. Several bytes decode to `0x0000`, and reverse tables include many gaps. Casing arrays are identity-like because Arabic has no case, so they do not solve shaping/bidi issues.
- Study notes: `pagefe` is the distinctive piece; it reveals reverse mapping relies heavily on Unicode Arabic Presentation Forms block rather than base `U+06xx` letters.
