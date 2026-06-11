# Research: sources/bpf-next/include/linux/soc/ti/ti-msgmgr.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/ti-msgmgr.h`
- Purpose: message payload structure for TI Message Manager mailbox transfers.
- Important symbols: `struct ti_msgmgr_message` with buffer length, pointer, expected RX channel, and RX timeout.
- Dependencies/integration: designed to be passed through `mbox_send_message`; clients must already know SoC-specific message width.
- Risks/study notes: the comment makes message size a platform contract external to the type system, so buffer sizing errors are easy.
