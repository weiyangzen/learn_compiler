# Research: sources/bpf-next/drivers/usb/host/pci-quirks.h

Source group: `group-003436-21c665e51a92`
Grouped report: `Docs/researches/groups/group-003436-21c665e51a92_research.md`

## `sources/bpf-next/drivers/usb/host/pci-quirks.h`
- Purpose: header-level interface for the PCI USB quirk helpers, with config-dependent stubs so callers can compile without scattering `#ifdef`s.
- Important symbols/config: `CONFIG_USB_PCI_AMD` controls AMD-specific APIs such as `usb_amd_prefetch_quirk()` and `usb_amd_pt_check_port()`. `CONFIG_USB_PCI` controls generic helpers like `uhci_reset_hc()`, `usb_asmedia_modifyflowcontrol()`, and Intel xHCI port routing helpers.
- Dependencies: expects `struct pci_dev` and `struct device` users from USB host code; it is a thin declaration layer over `pci-quirks.c`.
- Integration role: lets host-controller code call optional quirk hooks as no-ops when the corresponding config block is absent, keeping call sites simple.
- Risks: the stub coverage is intentionally selective; some APIs are only declared in enabled-config branches, so consumers still need to match their call patterns to Kconfig expectations.
- Study notes: this file is small but important for build behavior, because it defines which quirk logic is link-time optional versus always visible to callers.
