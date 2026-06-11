# Research: sources/bpf-next/drivers/cdx/cdx_msi.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/cdx_msi.c`
- Purpose: generic MSI-domain support for CDX devices.
- Important symbols: irq-chip callbacks `cdx_msi_write_msg()`, `cdx_msi_write_irq_lock()`, `cdx_msi_write_irq_unlock()`; exported device control helpers `cdx_enable_msi()` / `cdx_disable_msi()`; domain setup `cdx_msi_domain_init()`.
- Dependencies: OF `msi-map`, generic MSI domain APIs, `struct cdx_controller::ops->dev_configure`, controller-provided `msi_domain`.
- Integration role: bridges Linux MSI allocation/programming to firmware-mediated device configuration. MSI writes are deferred until `irq_bus_sync_unlock()` so controller callbacks can sleep.
- Risks: `cdx_msi_write_irq_unlock()` ignores controller callback errors; hwirq encoding hardcodes `msi_dev_id << 10 | msi_index`; domain init fails if DT `msi-map` or parent ITS domain is missing.
- Study notes: pay attention to the split between Linux-visible DeviceID (`of_map_id` result passed to parent ITS) and firmware-facing `cdx_dev->msi_dev_id` used in CDX device configuration.
