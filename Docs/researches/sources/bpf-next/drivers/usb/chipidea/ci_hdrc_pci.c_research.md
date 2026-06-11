# Research: sources/bpf-next/drivers/usb/chipidea/ci_hdrc_pci.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_pci.c`
- Purpose: PCI transport wrapper that turns specific PCI functions into a `ci_hdrc` child platform device and registers a generic no-op PHY.
- Important symbols: `struct ci_hdrc_pci`, per-platform `ci_hdrc_platform_data` variants, `ci_hdrc_pci_probe()/remove()`, PCI ID table.
- Dependencies/integration: allocates BAR0/IRQ resources for `ci_hdrc_add_device()` and uses `usb_phy_generic_register()` to satisfy PHY expectations.
- Risks/study notes: the comment explicitly warns about `ehci-pci` grabbing the device first. `nres` is fixed at 2 despite a `res[3]` array, so only MEM+IRQ are currently passed through.
