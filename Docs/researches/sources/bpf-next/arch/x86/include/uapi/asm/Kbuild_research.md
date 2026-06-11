# Research: sources/bpf-next/arch/x86/include/uapi/asm/Kbuild

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/Kbuild`
Purpose: Kbuild fragment marking generated UAPI syscall-number headers for x86 variants. Important symbols/config: `generated-y += unistd_32.h`, `unistd_64.h`, `unistd_x32.h`. Dependencies/integration: part of exported-header generation; feeds userspace-visible syscall header production. Risks/study notes: wrong generation list would break installed UAPI completeness for one ABI.
