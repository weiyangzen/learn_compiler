# Research: sources/bpf-next/fs/nls/nls_cp869.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp869.c`
- Purpose: NLS module for Greek codepage 869.
- Important symbols: `charset2uni` includes many unmapped bytes in the `0x80`-`0x9f` range, plus Greek capitals/lowercase spread across later blocks; reverse tables are mostly `page03`, with `page00/page20/page25`; `table.charset = "cp869"`.
- Dependencies/integration: registered as `"cp869"` in the NLS subsystem.
- Risks: unlike cp737, this encoding has numerous undefined bytes and a more fragmented Greek layout, so encode/decode failure is more likely; case arrays include many nontrivial Greek pairings and some gaps.
- Study notes: cp869 is a good contrast with cp737: both are Greek, but cp869 uses a more Windows-/codepage-style fragmented allocation.
