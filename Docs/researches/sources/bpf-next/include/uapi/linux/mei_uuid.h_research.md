# Research: sources/bpf-next/include/uapi/linux/mei_uuid.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mei_uuid.h`
- Purpose: Minimal UAPI type and constructors for little-endian UUIDs used by MEI.
- Important symbols/deps: Defines `uuid_le`, `UUID_LE(...)`, and `NULL_UUID_LE`; depends only on `<linux/types.h>`.
- Integration/risk/study notes: The macro materializes bytes in LE layout, so this is an ABI encoding helper rather than a generic UUID library; study this together with `mei.h` because MEI connect requests pass `uuid_le` directly.
