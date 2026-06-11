# Research: sources/bpf-next/arch/parisc/include/uapi/asm/sembuf.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/sembuf.h`
Purpose: user ABI for SysV semaphores.

Important symbols/configuration:
- `struct semid64_ds` with 32/64-bit timestamp layout split and padding.

Dependencies/integration:
- Uses `ipc64_perm`.

Risks/study notes:
- Another compat-layout-sensitive IPC structure.
