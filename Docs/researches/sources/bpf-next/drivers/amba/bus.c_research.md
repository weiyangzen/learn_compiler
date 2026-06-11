# Research: sources/bpf-next/drivers/amba/bus.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/amba/bus.c`
Purpose: Core Linux AMBA bus implementation: device/driver matching, periphid discovery, probe/remove, DMA/IOMMU configuration, sysfs, and registration helpers.

Important symbols/configuration: `amba_lookup()` matches `struct amba_id` tables, with extra CoreSight UCI checks in `amba_cs_uci_id_match()`. `amba_read_periphid()` powers/maps a device, reads PID/CID registers at the end of the resource window, and captures CoreSight `devarch/devtype`. `amba_match()` lazily populates `periphid` and suppresses permanent read failures by returning `-EPROBE_DEFER`. The bus type is `amba_bustype` with custom `match`, `probe`, `dma_configure`, PM ops, and uevent generation. Public registration helpers include `__amba_driver_register()`, `amba_device_alloc()`, `amba_device_add()`, `amba_device_register()`, and region helpers.

Dependencies: Clock framework (`apb_pclk`), PM domains/runtime PM, reset controls, OF IRQ/clock defaults, ACPI DMA configuration, IOMMU default-domain setup, and generic device core APIs.

Integration role: Foundation for AMBA PrimeCell/CoreSight device enumeration and binding. It mediates both firmware-described devices and manually allocated `amba_device`s.

Risks: `amba_match()` intentionally converts all periphid-read failures to `-EPROBE_DEFER`, which avoids driver-registration failure but can mask permanent hardware/firmware issues. Probe/remove PM bookkeeping is tightly ordered. `driver_override_show()` prints `dev->driver_override` directly, which assumes non-NULL string handling consistent with kernel helper expectations.

Study notes: The late “proxy” driver exists solely to trigger `amba_match()`/uevents in all-modular setups and avoid a chicken-and-egg autoload problem.
