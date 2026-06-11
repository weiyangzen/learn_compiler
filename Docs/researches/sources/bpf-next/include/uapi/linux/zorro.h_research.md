# Research: sources/bpf-next/include/uapi/linux/zorro.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/zorro.h`
Purpose: Amiga Zorro bus UAPI and board identification helpers. Important symbols are manufacturer/product extraction macros, `ZORRO_ID()`, `zorro_id`, GVP masks/flags, and packed ROM/config structs (`Node`, `ExpansionRom`, `ConfigDev`). Depends on `linux/types.h` and includes `linux/zorro_ids.h`; integration role is bus/device identification and board metadata layout. Risks: big-endian fields and packed historical structs mean host-endian assumptions are unsafe.
