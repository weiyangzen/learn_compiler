# Research: sources/bpf-next/drivers/misc/ibmasm/module.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/module.c`
- Purpose: top-level PCI driver/module lifecycle for IBM ASM service processors.
- Important symbols/configuration: `ibmasm_init_one()` performs PCI enable/request, `ioremap`, IRQ registration, remote input setup, driver-VPD send, OS-up send, filesystem registration hookup, and optional UART registration; `ibmasm_remove_one()` sends OS-down, shuts off heartbeats/interrupts, frees resources.
- Dependencies/integration: orchestrates every other IBM ASM source file and registers the PCI ID table for the RSA device.
- Risks/study notes: init ordering is meaningful because heartbeats and event buffer must exist before interrupts start delivering messages. `ibmasmfs_add_sp()` is called on probe, but visible remove path does not remove the SP from the global filesystem list.
