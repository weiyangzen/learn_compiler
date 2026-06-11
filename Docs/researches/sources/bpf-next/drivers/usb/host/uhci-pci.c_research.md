# Research: sources/bpf-next/drivers/usb/host/uhci-pci.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/uhci-pci.c`
PCI bus glue for UHCI: delegates reset to PCI-specific quirk helpers (`pci-quirks.h`), configures legacy/wakeup registers, detects vendor quirks for overcurrent polarity, HP reset delay, Intel wakeup behavior, and broken resume/global-suspend conditions, then exposes the `uhci_driver` PCI HCD. PM support explicitly disables PIRQ on suspend and reconfigures controller state on resume/restore, with `uhci_shutdown()` forcing the core into a dead/quiescent state. Integration is standard `usb_hcd_pci_probe/remove`; study risk is that many correctness decisions depend on vendor/DMI heuristics rather than capability bits.
