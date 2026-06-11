# Research: sources/bpf-next/include/linux/msg.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/msg.h`
- Internal SysV message-queue message object definition.
- Important symbols: `struct msg_msg` with list linkage, message type/size, segment chaining via `struct msg_msgseg *next`, and LSM/security pointer.
- Integration role: message queue implementation stores each queued message as one of these, with payload immediately following the header.
- Risks/study notes: the flexible “message follows immediately” layout means allocation and bounds handling live elsewhere but are security-sensitive. Chaining through `msg_msgseg` implies large messages may span segments.
