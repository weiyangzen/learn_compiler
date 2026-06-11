# Research: sources/bpf-next/arch/xtensa/include/uapi/asm/unistd.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/uapi/asm/unistd.h`
Purpose: Xtensa syscall-number UAPI and `sysxtensa` sub-op ABI. Key symbols: `SYS_XTENSA_*`, include of generated `unistd_32.h`. Integration role: userspace syscall ABI, especially fast arch-specific atomic syscalls. Risks/study notes: argument register mapping in comment must match entry assembly.
