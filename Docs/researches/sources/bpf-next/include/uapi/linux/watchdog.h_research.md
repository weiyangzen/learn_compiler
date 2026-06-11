# Research: sources/bpf-next/include/uapi/linux/watchdog.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/watchdog.h`
Purpose: generic watchdog userspace ioctl/status ABI. Important symbols are `struct watchdog_info`, `WDIOC_*` ioctls, option/status flags (`WDIOF_*`, `WDIOS_*`), and the ioctl base. Dependencies: `linux/ioctl.h`, `linux/types.h`; integration role is uniform userspace control across watchdog drivers. Risk/study note: `WDIOC_SETOPTIONS` is declared `_IOR`, which is historical ABI, not an invitation to “fix” it.
