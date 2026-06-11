# Research: sources/bpf-next/fs/nls/nls_cp860.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp860.c`
- Purpose: NLS module for Portuguese codepage 860.
- Important symbols: `charset2uni` mixes Portuguese accented letters with DOS graphics and Greek/math symbols; reverse tables are `page00/page03/page20/page22/page23/page25`; `table.charset = "cp860"`.
- Dependencies/integration: plugs into the NLS subsystem under `"cp860"`.
- Risks: many reverse mappings sit in several sparse pages, so table-generation correctness matters more than runtime code; exact mappings mean alternate Unicode punctuation/spacing variants won’t encode.
- Study notes: structurally very close to cp437/cp861/cp863/cp865, but the high-byte repertoire shifts to match locale needs.
