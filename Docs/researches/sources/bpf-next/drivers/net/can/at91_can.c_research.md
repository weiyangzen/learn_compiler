# Research: sources/bpf-next/drivers/net/can/at91_can.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/at91_can.c`
- Purpose: full CAN netdevice driver for Atmel AT91 on-chip controllers, with mailbox-based RX/TX and CAN RX offload integration.
- Important symbols: `struct at91_priv`, `enum at91_reg`, mailbox helpers (`AT91_MMR/MID/MSR/...`), device-type tables for SAM9263 vs SAM9X5, `at91_setup_mailboxes()`, `at91_start_xmit()`, `at91_mailbox_read()`, IRQ handlers, and probe/remove logic.
- Dependencies: Linux CAN core (`alloc_candev`, `open_candev`, error skb helpers), `can_rx_offload`, platform resources, clock API, optional PHY transceiver, OF match data, and sysfs only for the SAM9263-specific `mb0_id` knob.
- Integration role: exposes one CAN netdevice backed by a mailbox/FIFO hardware model. RX goes through timestamped rx-offload; TX uses echo skbs and mailbox priorities; line/frame errors are translated into standard CAN error frames.
- Risks: hardware errata shape behavior, especially mailbox 0 handling and bus-off recovery comments. The TX ring logic uses encoded mailbox/priority counters and intentionally stops the queue on wraparound. Probe uses older manual `request_mem_region`/`ioremap` patterns instead of devm for some resources.
- Study notes: read in this order: register definitions, device-type geometry helpers, mailbox/TX algorithm, IRQ/error handling, then probe/open/close. The comments around TX priority and mailbox usage are essential.
