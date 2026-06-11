# Research: sources/bpf-next/include/linux/pci-pwrctrl.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-pwrctrl.h`
Purpose: framework for powering up non-self-enumerable PCI devices via associated platform devices/resources before rescanning the bus. Important symbols are `struct pci_pwrctrl`, its `power_on/power_off` callbacks, readiness APIs, and `pci_pwrctrl_*_devices()` helpers behind `CONFIG_PCI_PWRCTRL`. Dependencies include notifier/workqueue/device-link infrastructure; integration role is bridging platform-resource sequencing with later PCI discovery while preserving PM/reset hierarchy via device links. Risks/study notes: this is a dual-device model by design, so lifecycle and rescan ordering are the main areas to study.
