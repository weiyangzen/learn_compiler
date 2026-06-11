# Research: sources/bpf-next/drivers/input/serio/rpckbd.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/rpckbd.c`
Purpose: Acorn RiscPC keyboard controller driver with explicit RX/TX IRQ handling around IOMD registers.  
Important symbols/configuration: `rpckbd_write()` waits for TX-ready bit in `IOMD_KCTRL`; `rpckbd_rx()` drains all pending bytes; `rpckbd_open()` resets the keyboard state machine and requests both IRQs.  
Dependencies/integration: platform driver named `"kart"`; exposes one `SERIO_8042` port.  
Risks/study notes: transmit IRQ handler is effectively a stub, implying it is only needed for hardware acknowledgement/ownership; memory ownership is split between `serio` and separate `rpckbd_data`, with only the latter freed explicitly on remove.
