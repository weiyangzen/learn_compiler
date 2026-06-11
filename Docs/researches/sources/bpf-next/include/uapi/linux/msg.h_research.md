# Research: sources/bpf-next/include/uapi/linux/msg.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/msg.h`
- Purpose: SysV message queue UAPI: control commands, flags, queue metadata structs, and default limits.
- Important symbols/deps: `MSG_STAT`, `MSG_INFO`, `MSG_NOERROR`, `MSG_EXCEPT`, `MSG_COPY`; legacy `struct msqid_ds`, flexible `struct msgbuf`, `struct msginfo`, and included arch-specific `msqid64_ds` via `<asm/msgbuf.h>`.
- Integration/risk/study notes: This header explicitly preserves obsolete layout for compatibility, so multiple generations of ABI coexist; kernel pointer fields in old structs are unused placeholders for userspace but still layout-significant.
