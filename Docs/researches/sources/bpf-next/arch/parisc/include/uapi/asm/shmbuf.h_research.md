# Research: sources/bpf-next/arch/parisc/include/uapi/asm/shmbuf.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/shmbuf.h`
Purpose: user ABI for SysV shared memory.

Important symbols/configuration:
- `struct shmid64_ds` with 32/64-bit timestamp split and padding.
- `struct shminfo64` export.

Dependencies/integration:
- Uses IPC and POSIX base types.

Risks/study notes:
- Same compat-layout sensitivity as other SysV IPC headers.
