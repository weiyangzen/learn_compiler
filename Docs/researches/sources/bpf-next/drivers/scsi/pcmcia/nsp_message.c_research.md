# Research: sources/bpf-next/drivers/scsi/pcmcia/nsp_message.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_message.c`
- **Purpose:** Message-in/message-out handling for the 16-bit NinjaSCSI driver.
- **Important symbols/config:** `nsp_message_in()` and `nsp_message_out()`, both built around polling because the hardware only interrupts on phase changes, not every message byte.
- **Dependencies/integration:** Called from `nspintr()` in `nsp_cs.c`; uses `MsgBuffer`, `MsgLen`, `nsp_expect_signal()`, `nsp_negate_signal()`, and `nsp_xfer()`.
- **Risks:** Message handling is bounded by fixed `MSGBUF_SIZE`, with no dynamic expansion. The logic is intentionally hardware-quirk-driven, so it assumes specific timing/phase behavior from the adapter.
- **Study notes:** This file explains why `nsp_cs.c` keeps explicit message buffers and phase polling instead of relying purely on IRQ-driven byte transfers.
