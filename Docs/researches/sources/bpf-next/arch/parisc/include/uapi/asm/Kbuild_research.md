# Research: sources/bpf-next/arch/parisc/include/uapi/asm/Kbuild

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/Kbuild`
Purpose: declares generated UAPI syscall headers.

Important symbols/configuration:
- `generated-y += unistd_32.h`
- `generated-y += unistd_64.h`

Dependencies/integration:
- Build-system input for exported syscall number headers.

Risks/study notes:
- Missing generated headers would break both kernel headers export and UAPI consumers.
