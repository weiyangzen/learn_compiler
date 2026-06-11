# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/Kbuild

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/Kbuild`
Purpose: declares generated UAPI syscall headers `unistd_32.h` and `unistd_64.h`. Dependencies/integration: this drives header generation during build; risk/study note: user-visible syscall number headers are build artifacts, not hand-maintained sources.
