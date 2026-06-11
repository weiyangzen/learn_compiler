# Research: sources/bpf-next/drivers/crypto/ccp/sp-platform.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sp-platform.c`
- Purpose: platform-bus variant of the SP driver, primarily for non-PCI deployments with CCP support.
- Important symbols: minimal `dev_vdata[]`, ACPI/OF match tables, platform IRQ discovery, DMA coherency handling via `axcache`, and `sp_platform_probe/remove/suspend/resume`.
- Dependencies/integration: uses the common `sp_device` framework and only wires CCP-visible pieces in the provided vdata.
- Risks: much simpler than PCI, but depends on firmware/DT/ACPI describing IRQ count and MMIO resources correctly.
- Study notes: this file shows how little of the framework is bus-specific once `sp_device` and vdata are populated.
