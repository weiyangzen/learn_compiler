# Research: sources/bpf-next/fs/nls/nls_cp855.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp855.c`
- Purpose: NLS module for Cyrillic codepage 855.
- Important symbols: `charset2uni` heavily interleaves uppercase/lowercase Cyrillic and Serbian/Macedonian-specific letters; reverse lookup uses `page00/page04/page21/page25`; `charset2lower`/`charset2upper` mostly form byte-pairs between adjacent upper/lower variants; `table.charset = "cp855"`.
- Dependencies/integration: standard module wiring with `"cp855"` charset registration.
- Risks: mixed-script/high-byte layout is hard to audit manually; `page04` carries most reverse mappings, so mistakes there break a large share of the encoding; `char2uni()` still treats NUL as invalid.
- Study notes: compare with cp866: cp855 intermixes cases, while cp866 groups uppercase and lowercase more cleanly.
