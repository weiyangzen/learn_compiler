# Research: sources/bpf-next/drivers/bluetooth/bluecard_cs.c

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/bluetooth/bluecard_cs.c`
- Purpose: PCMCIA HCI driver for Anycom BlueCard devices using direct I/O register access, dual TX/RX buffers, and LED control.
- Important symbols/configuration: `struct bluecard_info` stores PCMCIA device state, HCI device, timer-backed LED state, TX queue, RX state machine, and cached control register; register constants (`REG_COMMAND`, `REG_CONTROL`, `REG_INTERRUPT`, etc.) describe the card/FPGA interface; `bluecard_write_wakeup`, `bluecard_receive`, and `bluecard_interrupt` implement the transport; `bluecard_hci_set_baud_rate` sends a vendor HCI command and changes local hardware baud settings using special pseudo packet types `PKT_BAUD_RATE_*`.
- Dependencies: PCMCIA core, raw port I/O, timers, sk_buffs, Bluetooth HCI core, and shared IRQ handling.
- Integration role: full HCI transport for legacy PC Card hardware; probe/config allocates I/O/IRQ resources, brings up the FPGA/baseband, then registers an `hci_dev`.
- Risks: timing-sensitive hardware programming (`msleep`, `mdelay`), implicit semantics in status bits, and mixed use of pseudo packet types for baud changes; interrupt path toggles hardware interrupt enable directly and assumes port I/O is valid while the card is present.
- Study notes: the initialization sequence in `bluecard_open` is the best entry point; the runtime path is otherwise a straightforward interrupt-driven HCI framing state machine.
