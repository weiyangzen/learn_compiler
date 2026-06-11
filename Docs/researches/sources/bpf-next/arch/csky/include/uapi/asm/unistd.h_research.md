# Research: sources/bpf-next/arch/csky/include/uapi/asm/unistd.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/uapi/asm/unistd.h`
Includes `unistd_32.h` and remaps `__NR_sync_file_range2` over `__NR_sync_file_range`. This captures a syscall-number quirk visible to userspace and mirrored by the kernel syscall table aliasing.
