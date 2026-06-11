# Research: sources/bpf-next/drivers/soc/xilinx/zynqmp_power.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soc/xilinx/zynqmp_power.c`
Purpose: platform driver for `xlnx,zynqmp-power` that bridges Xilinx PM firmware callbacks into Linux suspend, orderly poweroff, and subsystem restart behavior, and exposes a `suspend_mode` sysfs control. Important symbols: `zynqmp_pm_probe()`, `register_event()`, workqueue-backed handlers `zynqmp_pm_init_suspend_work_fn()` and `zynqmp_pm_subsystem_restart_work_fn()`, mailbox path `ipi_receive_callback()`, IRQ fallback `zynqmp_pm_isr()`, and `DEVICE_ATTR_RW(suspend_mode)`. Dependencies: Xilinx PM firmware APIs (`xlnx-zynqmp.h`), Xilinx event manager, mailbox/IPI APIs, reboot/suspend core, and DT properties `mboxes` or `interrupts`.

Integration role: probe prefers Xilinx Event Manager, falls back to mailbox RX, then to threaded IRQ; restart support is only registered for Versal/Versal Net family node IDs. Risks: `ipi_receive_callback()` copies `sizeof(msg->len)` bytes into `payload`, which looks too small for a full callback payload; `zynqmp_pm_remove()` frees the mailbox channel only when `!rx_chan`, which appears inverted; global work pointers and `rx_chan` make singleton assumptions. Study notes: callback payload conventions differ between paths (`payload[0]` vs `payload[1]` start of args), and sysfs mode changes are forwarded to firmware via `zynqmp_pm_set_suspend_mode()`.
