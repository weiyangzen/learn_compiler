# Research: sources/bpf-next/include/sound/seq_oss_legacy.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/seq_oss_legacy.h`
- Purpose: tiny legacy compatibility shim around old OSS soundcard definitions.
- Important symbols/config: includes `<linux/soundcard.h>` and defines `SAMPLE_TYPE_AWE32` as `0x20` if absent.
- Dependencies/integration/risk: this is purely a compatibility header for old codepaths. Study note: its presence signals remaining build-time dependence on historical OSS token names.
