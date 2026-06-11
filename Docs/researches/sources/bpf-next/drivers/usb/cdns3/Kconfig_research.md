# Research: sources/bpf-next/drivers/usb/cdns3/Kconfig

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/Kconfig`
- Purpose: Kconfig surface for Cadence USB controller families: `cdns3` (USBSS/USB3 DRD) and `cdnsp` (CDNSP PCI DRD).
- Important symbols/configuration:
  - `USB_CDNS_SUPPORT`: umbrella feature; depends on USB support and DMA, selects `USB_ROLE_SWITCH`.
  - `USB_CDNS3`: main Cadence USB3 DRD core.
  - Feature splits under `USB_CDNS3`: `USB_CDNS3_GADGET`, `USB_CDNS3_HOST`.
  - Platform wrappers: `USB_CDNS3_PCI_WRAP`, `USB_CDNS3_TI`, `USB_CDNS3_IMX`, `USB_CDNS3_STARFIVE`.
  - Separate PCI CDNSP stack: `USB_CDNSP_PCI`, with `USB_CDNSP_GADGET` and `USB_CDNSP_HOST`.
- Dependencies:
  - Host pieces depend on built-in or module `USB`; gadget pieces depend on matching `USB_GADGET`.
  - Several wrappers gate on SoC arch configs or `COMPILE_TEST`.
- Integration role:
  - Defines which objects in the Makefile are built and whether common core is shared between host/gadget roles.
  - The empty `USB_CDNS_HOST` boolean is used as an internal selector for shared host support.
- Risks:
  - Build-as-module cases are explicitly special-cased; mixed built-in/module combinations matter for object selection.
  - `USB_CDNS3_GADGET` and `USB_CDNS3_HOST` are independent, so code must tolerate host-only or gadget-only builds.
- Study notes:
  - The file describes two related but distinct driver families: `cdns3` vs `cdnsp`.
  - Wrapper configs map cleanly to the glue files in this subset.
