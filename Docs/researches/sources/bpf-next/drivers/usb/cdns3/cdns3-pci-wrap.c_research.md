# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-pci-wrap.c

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-pci-wrap.c`
- Purpose: PCI glue that merges Cadence multi-function PCI resources into a single platform device for the generic `cdns-usb3` driver.
- Important symbols:
  - `struct cdns3_wrap`: persistent wrapper state, shared resource array, registered child platform device.
  - Resource IDs distinguish host IRQ, peripheral IRQ, OTG IRQ, and MMIO regions for host/device/DRD.
  - `cdns3_get_second_fun()`: discovers the sibling PCI function containing the complementary resources.
  - `cdns3_pci_probe()`: accumulates BAR/IRQ resources across the two functions and registers a `cdns-usb3` platform device once both halves are present.
- Dependencies:
  - PCI core, platform-device registration, Cadence PCI device IDs.
- Integration role:
  - Adapts a two-function PCI layout into the resource naming/layout expected by `cdns3-plat.c`.
- Risks:
  - Resource assembly depends on probing both PCI functions and on `devfn` being exactly `0` and `1`.
  - Lifetime management is asymmetric: one function may allocate the shared wrapper, the other triggers platform-device creation.
  - `cdns3_get_second_fun()` does not filter by bus/slot beyond vendor/device and devfn expectations; correctness depends on platform assumptions.
- Study notes:
  - This file does not implement controller logic; it is purely a resource aggregator/adapter.
  - The resource names it assigns (`host`, `peripheral`, `otg`, `xhci`, `dev`) must match the common platform driver’s lookups.
