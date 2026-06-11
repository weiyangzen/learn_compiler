# Research: sources/bpf-next/include/linux/fd.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fd.h`
- Purpose: compat definitions for floppy-disk ioctl data structures.
- Important symbols: `struct compat_floppy_struct` and `FDGETPRM32`.
- Dependencies/integration: only active under `CONFIG_COMPAT`, using `<linux/compat.h>` types to preserve 32-bit userspace ioctl layout on 64-bit kernels.
- Risks/study notes: purely ABI glue; pointer field `name` becomes `compat_caddr_t`, so any ioctl marshaling must preserve exact field order and width.
