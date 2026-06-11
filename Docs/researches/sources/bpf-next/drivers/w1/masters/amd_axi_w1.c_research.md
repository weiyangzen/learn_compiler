# Research: sources/bpf-next/drivers/w1/masters/amd_axi_w1.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/w1/masters/amd_axi_w1.c`
Purpose: platform driver for AMD AXI 1-wire programmable-logic host IP.

Important symbols/configuration: register map and opcodes (`AXIW1_*`), `struct amd_axi_w1_local`, IRQ-driven wait helper `amd_axi_w1_wait_irq_interruptible_timeout()`, and W1 callbacks `amd_axi_w1_touch_bit`, `amd_axi_w1_read_byte`, `amd_axi_w1_write_byte`, `amd_axi_w1_reset_bus`. Probe validates `AXIW1_IPID` and only accepts major version `1`.

Dependencies: MMIO, IRQs, platform resources, enabled clock, and W1 core registration via `w1_add_master_device()`.

Integration role: wraps this IP as a `w1_bus_master` with byte/bit/reset primitives, relying on hardware timing rather than GPIO bit-banging.

Risks: error paths in low-level ops return “inactive bus” values because W1 callbacks lack rich error channels; busy-wait loops mixed with interrupt waits can hang functionality if status bits/IRQs misbehave; version check is conservative and rejects future incompatible IPs.

Study notes: READY and DONE interrupts gate every command; software reset plus register clearing happens before registration.
