# Research: sources/bpf-next/drivers/usb/host/ehci-pci.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-pci.c`
- Purpose/key symbols: Main PCI bus glue for EHCI, centered on `ehci_pci_setup()` and `ehci_pci_reinit()`; it sets caps, applies a large vendor/device quirk matrix, discovers optional debug port capability, reads SBRN, and wires PCI suspend/resume into EHCI. Notable quirks toggle `has_tt`, `no_selective_suspend`, `use_dummy_qh`, `amd_pll_fix`, `frame_index_bug`, `has_synopsys_hc_bug`, `is_aspeed`, and Quark threshold register programming.
- Dependencies/integration/risks: Deeply coupled to PCI config space, `pci-quirks.h`, vendor-specific EHCI errata, and the generic `usb_hcd_pci_probe/remove/shutdown` helpers. Study this as the canonical quirk hub; risk is high because behavior is heavily conditioned on device IDs, and several fixes intentionally deviate from spec to survive broken silicon.
