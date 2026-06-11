# Research: sources/bpf-next/drivers/firmware/imx/imx-scu-irq.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/imx/imx-scu-irq.c`
Purpose: SCU IRQ support over mailbox/general MU interrupt channel, with notifier broadcasting and wakeup-source sysfs reporting. Important symbols are IRQ RPC message structs, `imx_scu_irq_get_status()`, `imx_scu_irq_group_enable()`, notifier registration APIs, workqueue handler `imx_scu_irq_work_handler()`, and `wakeup_src` sysfs attribute. Dependencies: SCU RPC transport (`imx_scu_call_rpc()`), mailbox, PM wakeup hooks, OF alias parsing, and firmware sysfs. Integration role: sideband SCU interrupt/status path layered on top of the core SCU IPC handle. Risks/study notes: sysfs `wakeup_source_show()` overwrites the same buffer in a loop and effectively reports the last nonzero group only.
