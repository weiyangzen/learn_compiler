# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-dev.c

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-dev.c`
- Purpose: Top-level platform driver for the C3 ISP pipeline. It manages MMIO/IRQ/PM/clocks, registers the media and V4L2 devices, wires subdevices/video nodes together, and handles frame interrupts.
- Important symbols/config: `c3_isp_read()`, `c3_isp_write()`, and `c3_isp_update_bits()` are the shared register access layer. `c3_isp_irq_handler()` clears `ISP_TOP_RO_IRQ_STAT`, runs stats/params/capture ISR hooks on frame end, increments `frm_sequence`, and queues SOF on frame reset. `isp_info` declares two clocks: `"vapb"` and `"isp0"`.
- Dependencies/integration: Calls `c3_isp_core_register()`, `c3_isp_resizers_register()`, `c3_isp_stats_register()`, `c3_isp_params_register()`, and capture registration from other translation units. Uses async notifier/fwnode graph to link the upstream sensor-facing subdevice into the ISP core sink.
- Risks/study notes: The probe order matters: media/V4L2 device first, then subdevices, then async notifier, then IRQ, then video nodes and links. Failure unwinding is explicit and worth tracing if debugging partial initialization. No explicit runtime-PM get/put is done here during IRQ-driven work; child stream enable paths appear responsible for powering the block.
