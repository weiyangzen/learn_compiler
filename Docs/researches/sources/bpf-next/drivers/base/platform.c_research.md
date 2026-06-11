# Research: sources/bpf-next/drivers/base/platform.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/platform.c`
- Purpose: main implementation of the platform bus: resource lookup, IRQ lookup/affinity, device allocation/registration, driver registration/probing, suspend/resume glue, DMA/IOMMU configuration, modalias/uevent support, and bus matching.
- Important symbols/config: `platform_bus_type`, `platform_bus`, `platform_get_resource*()`, `platform_get_irq*()`, `platform_device_alloc/add/register/unregister/register_full()`, `__platform_driver_register()`, `__platform_driver_probe()`, `__platform_create_bundle()`, PM helpers, and `platform_bus_init()`. Conditional behavior spans OF, ACPI, IOMEM, PM, IOMMU, SPARC.
- Dependencies/integration: central junction between firmware description (OF/ACPI/fwnode), generic device core, resource tree management, IRQ framework, PM domains, DMA configuration, and IOMMU default domains.
- Risks: many lifetime edges. `platform_device_add()` claims resources before `device_add()` and must unwind correctly; `PLATFORM_DEVID_AUTO` uses an `ida` that must be freed on every failure/removal path; `__platform_driver_probe()` explicitly forbids deferred probing and rewrites `.probe` after first registration; IRQ lookup mixes OF, ACPI, resource flags, and GPIO fallback semantics.
- Study notes: this file is foundational. Break it into themes when reading: resource/IRQ helpers, device object lifetime, driver registration patterns, PM wrappers, and bus matching/firmware integration.
