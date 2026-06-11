# Research: sources/bpf-next/drivers/usb/host/xhci-ext-caps.c

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-ext-caps.c`
- Purpose: scans xHCI extended capabilities and, for Intel vendor caps, instantiates an auxiliary `intel_xhci_usb_sw` platform device used for USB role switching.
- Important symbols: `xhci_create_intel_xhci_sw_pdev()`, `xhci_ext_cap_init()`, `USB_SW_DRV_NAME`, `USB_SW_RESOURCE_SIZE`, and the Cherryview-specific `role_switch_props`.
- Dependencies: platform device framework, firmware property API, PCI device IDs, xHCI quirks, and the extended-capability iterator from `xhci-ext-caps.h`.
- Integration role: bridges vendor-specific xHCI capability space into a separate child platform device, registered only when the host quirk requests it.
- Risks/study notes: resource window size is hardcoded; Cherryview gets a managed software node with `sw_switch_disable`; cleanup relies on `devm_add_action_or_reset()` rather than manual remove paths.
