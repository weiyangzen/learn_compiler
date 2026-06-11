# Research: sources/bpf-next/drivers/input/serio/pcips2.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/pcips2.c`
Purpose: PCI-attached PS/2 keyboard/mouse interface driver, apparently for Mobility Electronics docking hardware.  
Important symbols/configuration: fixed three-register layout, `pcips2_write()` waits for TX empty, ISR drains RX FIFO and synthesizes parity from both status bit and byte bitcount, `pcips2_open()` enables RX IRQs after claiming shared PCI IRQ.  
Dependencies/integration: PCI driver matched on vendor/device/class tuples; registers one serio port per PCI function.  
Risks/study notes: parity flag logic is unusual and worth checking against hardware documentation; TX path is pure busy-wait; probe allocates separate `pcips2_data` and `serio`, but only `pcips2_data` is freed on remove because serio ownership transfers to serio core unregister path.
