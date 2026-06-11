# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-keystone.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-keystone.c`
- Purpose: TI Keystone/AM65 wrapper that powers and initializes an optional USB3 PHY, optionally manages a wrapper IRQ block, and populates the DWC3 child.
- Key symbols/config: `struct dwc3_keystone`; USBSS register helpers `kdwc3_readl/writel`; wrapper IRQ bits `USBSS_IRQ_*`; `ti,am654-dwc3` skips wrapper IRQ programming entirely.
- Dependencies/integration: depends on generic PHY APIs (`phy_pm_runtime_get_sync`, `phy_reset/init/power_on`), runtime PM on the wrapper device, and `of_platform_populate()` for child registration.
- Risks/study notes: probe error paths unwind PM/PHY state manually; `kdwc3_disable_irqs()` reads from `IRQENABLE_SET_0` rather than CLR register semantics, so wrapper register behavior matters; AM65 special-casing suggests SoC-specific interrupt topology assumptions.
