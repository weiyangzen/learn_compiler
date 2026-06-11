# Research: sources/bpf-next/drivers/usb/core/hcd-pci.c

Source group: `group-003403-6ad31000e2bc`
Grouped report: `Docs/researches/groups/group-003403-6ad31000e2bc_research.md`

## `sources/bpf-next/drivers/usb/core/hcd-pci.c`
Purpose: PCI bus glue for USB host controller drivers (HCDs). Handles PCI resource setup/teardown, IRQ vector allocation, EHCI companion coordination, and PCI PM callbacks.

Important symbols/configuration:
- Companion coordination state: `companions_rwsem`, PCI class filters `CL_UHCI/OHCI/EHCI`.
- Companion iteration helpers: `for_each_companion()` plus callbacks `ehci_pre_add()`, `ehci_post_add()`, `non_ehci_add()`, `ehci_remove()`, `ehci_wait_for_companions()`.
- Probe/remove/shutdown:
  - `usb_hcd_pci_probe()`
  - `usb_hcd_pci_remove()`
  - `usb_hcd_pci_shutdown()`
- PM glue under `CONFIG_PM`:
  - shared helpers `suspend_common()`, `resume_common()`
  - system sleep wrappers and runtime PM wrappers
  - exported `usb_hcd_pci_pm_ops`
- PowerMac-specific ASIC power gating via `powermac_set_asic()` when configured.

Dependencies:
- PCI core: enable/disable, BAR inspection, IRQ vectors, power-state save/restore.
- Generic HCD layer: `usb_create_hcd()`, `usb_add_hcd()`, `usb_remove_hcd()`, `usb_hcd_irq()`, `usb_hc_died()`.
- EHCI companion model depends on `usb_hcd->self.hs_companion` and root-hub configuration control.

Integration role:
- Standard reusable PCI entry layer for HCD drivers, so controller-specific code can focus on `hc_driver` methods.
- Coordinates EHCI takeover of companion controllers during add/resume, avoiding transient root-hub misconfiguration noise.

Risks:
- Companion locking/order matters; `dev_set_drvdata()` is explicitly required under `companions_rwsem`.
- Probe path has many staged resources (PCI enable, IRQ vectors, HCD object, BAR mapping, `usb_add_hcd()`); unwind correctness matters.
- PM assumes root hubs are already suspended before PCI suspend proceeds.

Study notes:
- This file is about bus integration, not USB protocol.
- The EHCI companion handoff logic is the key historical behavior to understand here.
