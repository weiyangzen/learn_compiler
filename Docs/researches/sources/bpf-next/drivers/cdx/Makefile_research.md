# Research: sources/bpf-next/drivers/cdx/Makefile

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/Makefile`
- Purpose: build rules for the CDX subsystem.
- Important configuration: sets `DEFAULT_SYMBOL_NAMESPACE` to `"CDX_BUS"`, builds `cdx.o` and `controller/` when `CONFIG_CDX_BUS=y`, and conditionally adds `cdx_msi.o` under `CONFIG_GENERIC_MSI_IRQ`.
- Dependencies: symbol namespace ties exported symbols to CDX consumers; MSI support is optional at build time.
- Integration role: makes the bus core always part of the CDX build and layers controller/MSI pieces on top.
- Risks: controller directory is built off `CONFIG_CDX_BUS`, but its own objects are still gated inside `controller/Makefile`; namespace mismatches would break imports if consumers omit `MODULE_IMPORT_NS`.
- Study notes: this file explains why controller exports use `EXPORT_SYMBOL_NS_GPL(..., "CDX_BUS_CONTROLLER")` while core uses the default `CDX_BUS` namespace.
