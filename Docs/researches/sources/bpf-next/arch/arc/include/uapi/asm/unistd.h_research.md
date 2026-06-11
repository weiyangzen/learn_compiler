# Research: sources/bpf-next/arch/arc/include/uapi/asm/unistd.h

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/include/uapi/asm/unistd.h`
This UAPI file is only a thin include wrapper over `asm/unistd_32.h`, so ARC userland syscall numbering is defined elsewhere. Its purpose is ABI exposure rather than logic. Integration role is to feed libc and userspace builds the syscall table layout. Study note: any syscall ABI questions must be traced into the included 32-bit header, not this file.
