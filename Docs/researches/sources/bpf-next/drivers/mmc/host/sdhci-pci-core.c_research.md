# Research: sources/bpf-next/drivers/mmc/host/sdhci-pci-core.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-core.c`
Purpose: generic PCI-bus SDHCI driver plus a very large quirk/fixup matrix for vendor-specific controllers, power management, CQHCI variants, GPIO card-detect overrides, and per-device probe hooks.

Important symbols/configuration:
- Core objects are `struct sdhci_pci_chip` and `struct sdhci_pci_slot` (from included headers); this file manages chip-wide probe/remove/PM and per-slot host allocation/registration.
- The `struct sdhci_pci_fixes` mechanism drives almost everything vendor-specific: extra quirks, custom ops, private data size, probe hooks, add/remove host hooks, PM hooks, and DMI/GPIO CD overrides.
- There are many vendor families encoded inline: Ricoh, ENE, Marvell/Cafe, Intel (BYT/GLK/Merrifield/etc.), JMicron, SysKonnect, VIA, Realtek, AMD, plus external fixups like Arasan/O2/Synopsys/Genesys.
- CQHCI support is integrated for selected Intel eMMC variants via `sdhci_cqhci_irq`, `glk_cqhci_ops`, `glk_emmc_add_host`, and PM wrappers.
- The PCI device table `pci_ids[]` is effectively the driver’s hardware policy database.

Dependencies/integration:
- Builds on `sdhci`, `sdhci-pci`, `sdhci-cqhci`, `sdhci-uhs2`, MMC core, PCI runtime/system PM, ACPI DSM, DMI, GPIO lookup tables, and optional x86 IOSF-MBI.
- Generic probe flow: enable PCI device -> build `sdhci_pci_chip` from `pci_ids` fixups -> run chip probe hook -> probe each slot with `sdhci_alloc_host()` and mapped BAR -> apply slot hooks -> `sdhci_add_host()` or fixup add_host -> optionally enable runtime PM.

Risks:
- The file mixes framework code with large amounts of device-specific policy; local cleanups can accidentally break a narrow vendor quirk path.
- Intel code is especially stateful: ACPI DSMs, LTR PM QoS exposure, CQHCI, runtime retune workarounds, and power-control recovery.
- Slot probing assumes PCI slot-info semantics and BAR layout; any malformed device or quirked `num_slots` change can cascade into bad mapping/probing.
- PM error handling is mostly rollback loops; partial failures can leave already-resumed or already-suspended slots in mixed states.

Study notes:
- Read in layers: generic PM helpers, generic probe/remove path, then vendor quirk blocks one family at a time.
- The `sdhci_pci_fixes` struct and `pci_ids[]` mapping are the organizing backbone; understanding those makes the rest of the file navigable.
- For Intel paths, follow the chain from `probe_slot` to custom ops to PM hooks to debugfs/LTR helpers; the logic is spread across many helpers.
