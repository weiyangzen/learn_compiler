# Research: sources/bpf-next/arch/sparc/include/uapi/asm/Kbuild

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/Kbuild`
Purpose: UAPI build rule declaring generated syscall-number headers. Important symbols/config: `generated-y += unistd_32.h` and `generated-y += unistd_64.h`. Integration/risk/study: user-visible syscall tables come from generated headers, so arch UAPI build correctness depends on this file.
