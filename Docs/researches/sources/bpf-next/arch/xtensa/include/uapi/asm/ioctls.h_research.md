# Research: sources/bpf-next/arch/xtensa/include/uapi/asm/ioctls.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/uapi/asm/ioctls.h`
Purpose: Xtensa UAPI ioctl number definitions for file/tty/serial interfaces. Integration role: userland ABI header; numbers must remain stable. Risks/study notes: mixes `_IO*`-built values with hardcoded constants for termio/serial compatibility.
