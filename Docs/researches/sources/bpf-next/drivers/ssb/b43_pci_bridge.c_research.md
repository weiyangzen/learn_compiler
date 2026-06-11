# Research: sources/bpf-next/drivers/ssb/b43_pci_bridge.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/b43_pci_bridge.c`
- Purpose: tiny PCI driver table used to attach older Broadcom 43xx wireless PCI devices to SSB PCI host registration.
- Important symbols: `b43_pci_bridge_tbl`, `b43_pci_bridge_driver`, `b43_pci_ssb_bridge_init/exit`.
- Dependencies/integration: depends on `ssb_pcihost_register/unregister` from private SSB code; registration is triggered from `ssb_modinit()` in `main.c`.
- ABI/binding details: the PCI device ID list is the only substantive content; `MODULE_DEVICE_TABLE(pci, ...)` exports it for modalias-based loading.
- Risks: device coverage is entirely hardcoded; one entry uses decimal `43222` instead of hex style, matching the same numeric device ID but easy to misread during review.
- Study notes: this is not a bridge implementation itself, only a compact way to reuse the generic PCI-host path for specific Broadcom WLAN PCI IDs.
