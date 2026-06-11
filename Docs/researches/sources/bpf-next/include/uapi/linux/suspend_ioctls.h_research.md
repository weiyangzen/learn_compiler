# Research: sources/bpf-next/include/uapi/linux/suspend_ioctls.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/suspend_ioctls.h`
Purpose: hibernation snapshot/resume control ABI. Important symbols: packed `struct resume_swap_area`, `SNAPSHOT_*` ioctl set, and `SNAPSHOT_IOC_MAXNR`; depends on `<linux/types.h>`. Integration role: userspace power-management tools coordinate snapshot freeze, image sizing, swap-area setup, restore, and power-off. Risks/study: uses `__kernel_loff_t` and packed layout for cross-arch ABI; ioctl numbering must remain fixed.
