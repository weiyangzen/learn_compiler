# Research: sources/bpf-next/drivers/net/wan/wanxl.h

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/wanxl.h`
- Purpose: shared host/firmware ABI and hardware register definitions for wanXL.
- Important symbols/config: doorbell bit numbers, mailbox offsets, cable-status encodings, queue sizes, `BUFFER_LENGTH`, and shared descriptor/status structs `desc_t` and `port_status_t`.
- Dependencies: consumed by both `wanxl.c` and `wanxlfw.S`.
- Integration role: this file is the binary contract between the Linux driver and the board firmware. Fields like `STATUS_TX_DESCS` offsets and packed descriptor semantics are firmware-visible.
- Risks/study notes: comments explicitly say firmware must be rebuilt if certain constants change. `allowed` alignment/layout assumptions matter because the firmware accesses struct fields by offset, not by C type names.
