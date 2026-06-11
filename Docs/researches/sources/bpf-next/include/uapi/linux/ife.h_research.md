# Research: sources/bpf-next/include/uapi/linux/ife.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/ife.h`
- Purpose: metadata type IDs for IFE.
- Important symbols: `IFE_METAHDRLEN`, `IFE_META_*`, `IFE_META_MAX`.
- Dependencies/integration: standalone small header, likely consumed by traffic-control/encapsulation logic.
- Risks: enum starts at `1`, with `0` absent; comment notes runtime override possibility for max metadata.
- Study notes: purely identifier namespace, no wire structs beyond header length constant.
