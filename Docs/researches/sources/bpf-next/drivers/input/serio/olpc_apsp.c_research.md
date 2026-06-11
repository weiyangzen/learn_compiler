# Research: sources/bpf-next/drivers/input/serio/olpc_apsp.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/olpc_apsp.c`
Purpose: OLPC AP/SP bridge that demultiplexes keyboard and touchpad traffic carried through Marvell security-processor registers instead of a real PS/2 controller.  
Important symbols/configuration: register offsets and port tags (`KEYBOARD_PORT`, `TOUCHPAD_PORT`); `olpc_apsp_write()` waits for command FIFO space; shared IRQ `olpc_apsp_rx()` selects serio target from upper byte and wakes the system.  
Dependencies/integration: platform/of driver using MMIO resources and one IRQ; registers one translated keyboard port (`SERIO_8042_XL`) and one auxiliary/touchpad port (`SERIO_8042`).  
Risks/study notes: open/close reference counting gates a single hardware interrupt source for two ports; write path busy-waits for up to 50 ms; firmware/protocol coupling is strong because register semantics are custom, not standard PS/2 controller behavior.
