# Research: sources/bpf-next/include/uapi/linux/fsmap.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fsmap.h`
- Purpose: generic reverse-mapping / physical-space query ABI for `FS_IOC_GETFSMAP`.
- Important symbols: `struct fsmap`, `struct fsmap_head`, helpers `fsmap_sizeof()` and `fsmap_advance()`, header/output flags `FMH_*`, record flags `FMR_OF_*`, special-owner macros/constants, and the ioctl itself.
- Dependencies/integration/risk: flexible-array ioctl ABI over `<linux/types.h>`; callers must seed low/high keys and iterate using returned records. The inline helpers in a UAPI header are notable because they codify intended iteration behavior.
