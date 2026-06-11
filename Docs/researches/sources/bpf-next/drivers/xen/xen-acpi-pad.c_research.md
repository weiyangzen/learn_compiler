# Research: sources/bpf-next/drivers/xen/xen-acpi-pad.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-acpi-pad.c`
- Purpose: bridges ACPI processor-aggregator notifications to Xen core-parking hypercalls so Dom0 can idle CPUs according to firmware hints.
- Important symbols/configuration: ACPI notify constant `0x80`, mutex `xen_cpu_lock`, hypercall wrappers `xen_acpi_pad_idle_cpus()` and `xen_acpi_pad_idle_cpus_num()`, and `_PUR` parsing in `acpi_pad_pur()`.
- Dependencies/integration: depends on ACPI device notifications, Xen platform op `XENPF_core_parking`, and platform-driver registration against ACPI HID `ACPI000C`.
- Risks: functionality exists only for Dom0 on Xen 4.2+, and firmware data quality matters because `_PUR` directly influences parked CPU count. Locking is simple but global, so notification bursts serialize through one mutex.
- Study notes: the driver mostly reacts to ACPI notifications rather than actively polling. On notification, it reads `_PUR`, sets the Xen idle CPU target, then reports the result back through `_OST`.
