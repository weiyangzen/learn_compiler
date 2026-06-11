# Research: sources/bpf-next/drivers/zorro/zorro.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/zorro.h`
- Purpose: internal header exposing the Zorro bus type, optional naming hook, and sysfs attribute groups.
- Dependencies/integration: shared by core bus, driver, and sysfs code; `zorro_name_device()` becomes a no-op when `CONFIG_ZORRO_NAMES` is off. Study note: this header is the narrow internal seam between enumeration and presentation.
