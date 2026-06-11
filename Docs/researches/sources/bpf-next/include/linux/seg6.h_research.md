# Research: sources/bpf-next/include/linux/seg6.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seg6.h`
- Purpose: thin kernel wrapper that re-exports Segment Routing v6 core UAPI definitions.
- Important symbols/configuration: only includes `<uapi/linux/seg6.h>`.
- Dependencies/integration/risk/study notes: no kernel-private API is added here; any behavior is elsewhere. Study only if you need the include path used by in-kernel SRv6 code.
