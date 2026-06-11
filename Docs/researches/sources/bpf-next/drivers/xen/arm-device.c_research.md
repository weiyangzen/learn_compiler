# Research: sources/bpf-next/drivers/xen/arm-device.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/xen/arm-device.c`
- Purpose: maps and unmaps platform/AMBA MMIO resources into Xen Dom0 guest physical space when devices appear or disappear.
- Important symbols/config: `xen_map_device_mmio()`, `xen_unmap_device_mmio()`, bus notifier callbacks for platform and optional AMBA buses, `arch_initcall()` registration gated by `xen_initial_domain()` and `!acpi_disabled`.
- Dependencies/integration: Xen memory hypercalls `XENMEM_add_to_physmap_range` / `remove_from_physmap`, platform bus and AMBA bus notifier infrastructure, ARM/Xen page size assumptions.
- Risks: partial mapping failure triggers unmap rollback only up to previously processed resources; Dom0-only behavior; PVMMU comments highlight page-granularity assumptions elsewhere in Xen memory handling.
- Study notes: this file is about maintaining the guest-visible MMIO aperture for discovered firmware-described devices.
