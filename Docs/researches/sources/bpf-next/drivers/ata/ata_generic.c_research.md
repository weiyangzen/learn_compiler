# Research: sources/bpf-next/drivers/ata/ata_generic.c

Source group: `group-001042-925168f34861`
Grouped report: `Docs/researches/groups/group-001042-925168f34861_research.md`

## `sources/bpf-next/drivers/ata/ata_generic.c`
Purpose: generic libata PCI IDE driver for controllers that implement standard bus-master IDE but lack a better chipset-specific driver. It deliberately trusts BIOS-programmed timings instead of retuning hardware.

Important symbols/configuration: `DRV_NAME`/`DRV_VERSION`; driver-data flags `ATA_GEN_CLASS_MATCH`, `ATA_GEN_FORCE_DMA`, `ATA_GEN_INTEL_IDER`; `generic_set_mode()` forces baseline `pio_mode`/`dma_mode` bookkeeping, then derives actual DMA-vs-PIO from BMDMA status bits or forced DMA; `is_intel_ider()` identifies Intel IDE-R by probing config offsets `0xF8` and `0x40`; module param `all_generic_ide` controls whether the driver claims generic IDE-class devices.

Dependencies: PCI config-space helpers, libata core (`ata_pci_bmdma_init_one()`, `ata_bmdma_port_ops`, transfer-mask helpers), SCSI host template macros, and vendor/device IDs from PCI headers.

Integration role: `ata_generic_init_one()` is the probe gatekeeper. It rejects generic class matches unless `all_generic_ide` is set, filters Intel devices so chipset drivers can win unless the device looks like IDE-R, blocks known broken function numbers for UMC/OPTi, refuses IO-disabled controllers, applies vendor quirks (`ata_pci_bmdma_clear_simplex()` for ALi, `pcim_enable_device()` for ATI), then hands off to libata BMDMA initialization. The PCI ID table ends with a catch-all IDE class match, so ordering is intentional.

Risks: mode reporting is inferred from firmware state and DMA enable bits, not actively programmed, so stale BIOS setup can misdescribe capabilities; `ATA_GEN_FORCE_DMA` can overtrust hardware; Intel IDE-R detection depends on writable/non-writable config semantics; catch-all matching is intentionally dangerous enough to be opt-in.

Study notes: this file is useful as the “minimal libata PCI driver” pattern: small `ata_port_operations`, conservative probe filtering, and heavy reuse of libata defaults. Compare with chipset-specific drivers to see how much hardware policy is omitted here.
