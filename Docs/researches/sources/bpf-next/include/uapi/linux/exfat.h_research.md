# Research: sources/bpf-next/include/uapi/linux/exfat.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/exfat.h`
- Purpose: exFAT-specific ioctl surface, currently just shutdown control.
- Important symbols: `EXFAT_IOC_SHUTDOWN` and shutdown mode flags `EXFAT_GOING_DOWN_DEFAULT`, `FULLSYNC`, `NOSYNC`.
- Dependencies/integration/risk: depends on `<linux/types.h>` and `<linux/ioctl.h>`; ioctl number matches the common `'X',125` shutdown slot used by several filesystems. Risk is semantic drift across fs-specific shutdown flag meanings.
