# Research: sources/bpf-next/include/linux/cdev.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/cdev.h`
Purpose: character-device core type and registration helpers. Important symbols are `struct cdev`, `cdev_init/alloc/add/del`, parent/device binding helpers, and `cd_forget()`. Dependencies are kobject, device model, dev_t, and module ownership; integration role is the standard char-device publishing path. Risk/study note: `struct cdev` is `__randomize_layout`, so external code must not depend on field order.
