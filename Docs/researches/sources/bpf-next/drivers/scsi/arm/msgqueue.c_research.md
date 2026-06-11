# Research: sources/bpf-next/drivers/scsi/arm/msgqueue.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/msgqueue.c`
- Purpose: Tiny fixed-pool message queue used by `fas216` to assemble outgoing SCSI messages and track FIFO positions for retries/reject handling.
- Important symbols/config: `msgqueue_initialise()` seeds a free list over `entries[NR_MESSAGES]`; `msgqueue_addmsg()` variadically fills `struct message`; `msgqueue_msglength()`, `msgqueue_getmsg()`, and `msgqueue_flush()` provide the minimal API the core uses.
- Dependencies/integration: only depends on `msgqueue.h`; `fas216` uses it for IDENTIFY, TAG, SDTR, ABORT, MESSAGE_REJECT, and related protocol traffic.
- Risks/study notes: no bounds check enforces `length <= sizeof(msg.msg)`, so oversized callers can overflow `char msg[8]`; there is no locking, so callers must serialize externally; capacity is only `NR_MESSAGES = 4`, which is enough for the visible use cases but easy to exhaust if future messaging grows.
