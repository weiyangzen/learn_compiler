# Research: sources/bpf-next/drivers/acpi/osl.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/osl.c`
- Purpose: the ACPI OS services layer for Linux, covering table/root discovery, iomem mapping cache, interrupt hookup, deferred execution/workqueues, semaphores/spinlocks, generic memory/port/PCI accessors, hotplug scheduling, and multiple ACPI boot-policy knobs.
- Important symbols/config: permanent mapping cache `acpi_ioremaps` with `acpi_os_map_iomem()` / `acpi_os_unmap_iomem()`, SCI install/remove, `acpi_os_execute()`, `acpi_hotplug_schedule()`, `acpi_os_initialize{,1}()`, `acpi_os_terminate()`, and boot params like `acpi_enforce_resources=`, `acpi_os_name=`, `acpi_no_auto_serialize`, `acpi_no_static_ssdt`.
- Dependencies/integration, risks, study notes: this is ACPICA’s Linux shim and touches EFI, security lockdown, PCI, workqueues, IRQs, RCU, and ACPI globals; the most delicate areas are refcounted permanent mappings with RCU teardown, mixed `kmap`/`ioremap` paths, fixed-size `vsprintf` logging, and the many policy side effects hidden behind boot parameters.
