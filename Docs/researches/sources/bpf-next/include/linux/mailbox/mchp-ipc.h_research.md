# Research: sources/bpf-next/include/linux/mailbox/mchp-ipc.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/mailbox/mchp-ipc.h`
- Purpose: Microchip IPC mailbox message and channel layout definitions.
- Important symbols: `struct mchp_ipc_msg` (buffer pointer + size) and `struct mchp_ipc_sbi_chan` carrying TX/RX buffer bases, physical addresses, IRQs, channel ID, and max message size.
- Dependencies/integration: depends on mailbox controller types and physical address handling; likely shared between controller and SBI/firmware-facing clients.
- Risks/study notes: multiple virtual and physical buffer pointers imply strict setup/consistency requirements; `u16 size` limits single-message length independently of `max_msg_size`.
