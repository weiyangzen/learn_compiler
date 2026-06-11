# Research: sources/bpf-next/arch/s390/include/uapi/asm/guarded_storage.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/guarded_storage.h`
Defines userspace guarded-storage control blocks (`gs_cb`, `gs_epl`), operation constants, and inline load/store helpers using raw instructions. The layout is packed and instruction-coupled, so field ordering is the critical study point.
