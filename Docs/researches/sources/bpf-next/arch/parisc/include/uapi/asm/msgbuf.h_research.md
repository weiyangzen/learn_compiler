# Research: sources/bpf-next/arch/parisc/include/uapi/asm/msgbuf.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/msgbuf.h`
Purpose: user ABI for SysV message queue descriptor.

Important symbols/configuration:
- `struct msqid64_ds` branches layout on `__BITS_PER_LONG`.
- Preserves extra padding/unusued slots for compatibility.

Dependencies/integration:
- Uses `ipc64_perm` and bitness header.

Risks/study notes:
- Timestamp high/low split on 32-bit is easy to mishandle in compat paths.
