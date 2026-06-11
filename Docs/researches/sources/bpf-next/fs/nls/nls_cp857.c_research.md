# Research: sources/bpf-next/fs/nls/nls_cp857.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp857.c`
- Purpose: NLS module for Turkish codepage 857.
- Important symbols: `charset2uni` adds Turkish `İ/ı`, `Ş/ş`, `Ğ/ğ`; reverse lookup is in `page00/page01/page25`; case tables explicitly encode Turkish-specific dotted/dotless I behavior at the byte level; `table.charset = "cp857"`.
- Dependencies/integration: registered in the kernel NLS table as `"cp857"`.
- Risks: some decode entries are `0x0000` in `charset2uni` (`0xd5`, `0xe7`, `0xf2`), so certain bytes are invalid by design; Turkish casing is notoriously subtle, and this table only models codepage-local byte mappings, not full Unicode casing semantics.
- Study notes: this file is one of the clearest examples where case-fold arrays matter as much as the byte<->Unicode map.
