# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_core.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_core.c`
- Purpose: gadget-side hardware bring-up, interrupt handling, FIFO allocation, endpoint configuration, and controller initialization/teardown.
- Important symbols: `ep_fifo_alloc/free`, `mtu3_device_enable/disable`, `mtu3_start/stop`, `mtu3_config_ep`, `mtu3_hw_init`, `mtu3_irq`, and `ssusb_gadget_init/exit/suspend/resume`.
- Dependencies/integration: depends on `mtu3_qmu_*`, gadget setup/cleanup callbacks, platform IRQ/resource helpers, runtime PM hooks, and many register definitions from `mtu3_hw_regs.h`.
- Risks/study notes: FIFO allocator uses bitmaps with power-of-two segment rounding; speed change ISR mutates ep0 maxpacket and connection state; threaded IRQ registration uses only a thread handler (`NULL` hard IRQ, `IRQF_ONESHOT`); hardware-version branching (`gen2cp`) changes endpoint CSR field encoding and DMA capabilities.
