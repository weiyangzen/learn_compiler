# Research: sources/bpf-next/drivers/irqchip/irq-gic-its-msi-parent.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-its-msi-parent.c`
- Purpose: MSI parent-domain glue for GIC ITS, specializing MSI allocation prep for PCI and platform MSI on GICv3 and GICv5 ITS implementations.
- Important symbols: `gic_v3_its_msi_parent_ops`, `gic_v5_its_msi_parent_ops`, ITS frame address translation helpers, and per-bus `msi_prepare` callbacks.
- PCI path: `its_pci_msi_prepare()` accounts for DMA aliasing bridges, proxy devices, and DevID derivation; `its_v5_pci_msi_prepare()` also resolves a translate-frame physical address and stores it in `scratchpad[1]`.
- Platform-MSI path: `its_pmsi_prepare()` / `its_v5_pmsi_prepare()` derive DeviceID from OF `msi-parent` or `msi-map` / ACPI IORT and allocate at least 32 or power-of-two vectors depending on ITS generation.
- Integration: `its_init_dev_msi_info()` and `its_v5_init_dev_msi_info()` wrap `msi_lib_init_dev_msi_info()` then swap in ITS-specific prepare/teardown callbacks based on `bus_token`.
- Risks/study notes: behavior depends on MSI framework internals and parent domain ops existing; several FIXME comments note that domain sizing should ideally move to a later post-creation hook.
