# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_mbox.h

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_mbox.h`
- Purpose: defines the BAR-memory mailbox ABI, message header format, scatter-gather message buffers, queue descriptors, and public mailbox APIs.
- Important symbols: `OCTEP_CTRL_MBOX_MAGIC_NUMBER`, `union octep_ctrl_mbox_msg_hdr`, `struct octep_ctrl_mbox_msg`, `struct octep_ctrl_mbox_q`, and `struct octep_ctrl_mbox`.
- Dependencies/integration: paired exactly with `octep_ctrl_mbox.c`; higher-level control-plane code fills `octep_ctrl_mbox_msg` and relies on the flag bits (`REQ/RESP/NOTIFY/CUSTOM`) and VF routing fields.
- Risks: the BAR-memory layout is a hard ABI with firmware; changes here are wire-format changes. The header bitfield uses implementation-defined C bitfield packing, so compatibility assumes matching compiler/ABI on both sides or only host-side interpretation of the structured view.
- Study notes: the comment block documents the shared-memory map clearly; queue sizes are byte sizes, not element counts.
