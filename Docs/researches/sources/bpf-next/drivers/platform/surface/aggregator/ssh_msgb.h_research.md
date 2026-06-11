# Research: sources/bpf-next/drivers/platform/surface/aggregator/ssh_msgb.h

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/ssh_msgb.h`
- Purpose: inline message-builder helpers for encoding Surface Serial Hub wire packets.
- Important symbols: `struct msgbuf`, `msgb_init()`, `msgb_push_syn()`, `msgb_push_frame()`, `msgb_push_ack()`, `msgb_push_nak()`, and `msgb_push_cmd()`.
- Dependencies: unaligned helpers, public SSAM request definitions, serial-hub protocol constants/types, and `ssh_crc()`.
- Integration role: `controller.c` uses this path indirectly in `ssam_request_write_data()` to serialize requests with SYN, frame header, command payload, and CRCs.
- Risks/study notes: bounds checks are present for fixed-size pushes, but `msgb_push_buf()` assumes callers already guaranteed capacity; all encoding is little-endian and tightly coupled to protocol field order.
