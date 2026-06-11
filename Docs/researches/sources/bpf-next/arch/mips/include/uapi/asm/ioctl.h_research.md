# Research: sources/bpf-next/arch/mips/include/uapi/asm/ioctl.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/ioctl.h`
- MIPS UAPI `_IOC_*` bit-width and direction-bit definitions, then includes asm-generic ioctl helpers.
- Notable detail: `_IOC_NONE` is `1U`, not zero, for OSF/1 compatibility and old-ioctl detection.
- Study note: ioctl number packing is a stable userspace ABI.
