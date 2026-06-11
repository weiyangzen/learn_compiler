# Research: sources/bpf-next/arch/sh/boards/mach-landisk/gio.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-landisk/gio.c`
Purpose: board-specific character driver exposing arbitrary GIO MMIO reads/writes through ioctls. Important symbols: single-open enforcement via `openCnt`, stateful address selection with `GIODRV_IOCSGIOSETADDR`, width-specific access cases in `gio_ioctl()`, and a `cdev` allocated in `gio_init()`. Dependencies/integration: user API is defined in `mach-landisk/mach/gio.h`; device lifetime is module-based, separate from platform devices. Risks/study: this is effectively privileged raw MMIO access from userspace, with only minimal alignment checks and a global shared target address.
