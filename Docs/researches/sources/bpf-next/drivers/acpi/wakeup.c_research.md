# Research: sources/bpf-next/drivers/acpi/wakeup.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/wakeup.c`
Purpose: Manages ACPI wake-capable devices and a secondary wakeup-handler registry for devices sharing the SCI IRQ.

Important symbols/configuration: `acpi_enable_wakeup_devices()` and `acpi_disable_wakeup_devices()` iterate `acpi_wakeup_device_list`, gate on `dev->wakeup.flags.valid`, sleep-state compatibility, and either `device_may_wakeup()` or `prepare_count`, then toggle GPE wake masks and wake power. `acpi_wakeup_device_init()` initializes button-like wake devices at boot. `acpi_register_wakeup_handler()` / `acpi_unregister_wakeup_handler()` manage `struct acpi_wakeup_handler` list entries; `acpi_check_wakeup_handlers()` runs them.

Dependencies: ACPI wakeup metadata on `struct acpi_device`, GPE helpers, Linux device wakeup API, SCI IRQ globals, and internal ACPI sleep paths.

Integration role: Part of suspend/resume sequencing. The handler API lets non-ACPI drivers disambiguate wake events when their IRQ is shared with the SCI.

Risks: Comments explicitly avoid `acpi_device_lock` in suspend paths; safety depends on no hotplug during S-state transitions. Registered wakeup handlers are assumed quiescent when `acpi_check_wakeup_handlers()` runs and are walked without locking.

Study notes: `acpi_register_wakeup_handler()` is a no-op unless `wake_irq` equals the SCI IRQ, so many callers may “succeed” without actually being registered.
