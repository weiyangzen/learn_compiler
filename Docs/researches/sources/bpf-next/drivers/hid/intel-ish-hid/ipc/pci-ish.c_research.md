# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ipc/pci-ish.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ipc/pci-ish.c`
- Purpose: PCI glue for the ISH transport: device match, BAR mapping, IRQ setup, PM integration, firmware-generation metadata, and user-visible firmware version sysfs.
- Important symbols: `ish_pci_tbl`, `ishtp_driver_data[]` with firmware generation strings, `ish_probe()`, `ish_suspend()/ish_resume()`, and firmware attribute group `firmware/{base_version,project_version}`.
- Integration role: creates the `ishtp_device` via `ish_dev_init()`, hooks `ish_irq_handler`, then starts the transport with `ish_init()`.
- Dependencies: PCI core, ACPI/PM helpers, tracing, IPC backend, ISHTP transport, and sysfs attribute groups.
- Risks: `ish_resume_device` and `resume_work` are globals, again suggesting singleton assumptions. Suspend/resume has split D0i3 vs D3 behavior and uses async work, so state transitions are nontrivial.
- Study notes: this file explains platform bring-up and PM policy; transport protocol details live below in `ipc.c` and `ishtp/`.
