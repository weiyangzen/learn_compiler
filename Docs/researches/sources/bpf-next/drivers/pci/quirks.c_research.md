# Research: sources/bpf-next/drivers/pci/quirks.c

Source group: `group-002963-c3b396b5afd7`
Grouped report: `Docs/researches/groups/group-002963-c3b396b5afd7_research.md`

## `sources/bpf-next/drivers/pci/quirks.c`

Purpose: central PCI core quirk registry and dispatcher. It encodes vendor/device/class-specific workarounds that mutate `struct pci_dev`, PCI config space, bridge resources, MSI/ATS/ACS/reset policy, DMA aliasing, and power-management behavior across probe, enable, suspend/resume, and final init phases.

Important symbols/configuration:
- `pcie_failed_link_retrain()` is a standalone helper for a specific downstream-link training failure pattern; it checks link status/`LBMS`, temporarily forces `2.5GT/s`, retrains, then may lift the restriction for known-safe ASMedia devices.
- `pci_do_fixups()`, `pci_fixup_device()`, and the `__start/__end_pci_fixups_*` linker sections are the dispatch core. `DECLARE_PCI_FIXUP_*` macros populate those sections by pass: `early`, `header`, `final`, `enable`, `resume`, `resume_early`, `suspend`, `suspend_late`.
- `pci_apply_final_quirks()` runs as `fs_initcall_sync()`, enables final-pass dispatch for already-enumerated devices, and derives/validates global `pci_cache_line_size`.
- Large policy tables/functions exist for device-specific reset (`pci_dev_specific_reset()` / `pci_dev_reset_methods[]`), ACS capability emulation and enabling (`pci_dev_specific_acs_enabled()`, `pci_dev_specific_enable_acs()`, `pci_dev_specific_disable_acs_redir()`), DMA requester alias quirks, MSI/MSI-X disable rules, ASPM restrictions, ROM overlap defects, FLR/bus reset bans, ATS bans, and device-link creation for multifunction GPUs.

Dependencies/integration role:
- Heavily coupled to PCI core internals through `struct pci_dev` fields (`no_msi`, `broken_intx_masking`, `d3hot_delay`, `dev_flags`, `acs_capabilities`, `pasid_no_tlp`, `clear_retrain_link`, etc.), config-space helpers, resource APIs, and bus walking.
- Build-time behavior is split by config gates such as `CONFIG_X86_IO_APIC`, `CONFIG_PCI_MSI`, `CONFIG_PCI_ATS`, `CONFIG_PCIEASPM`, `CONFIG_PCIE_DPC`, `CONFIG_ACPI`, `CONFIG_DMAR_TABLE`, `CONFIG_ARM64 && CONFIG_PCI_ATS`, so visible semantics vary materially by architecture and kernel config.
- This file is infrastructure for the rest of PCI enumeration/probing: drivers often rely on these mutations having happened before they bind.

Risks:
- Most quirks write undocumented or chipset-specific config registers; wrong match conditions can corrupt resource layout, disable features globally, or break resets/interrupt routing.
- Several quirks permanently change device identity/class (`pdev->class`), BAR sizing/resource ranges, or ACS/MSI visibility; that changes downstream driver matching and IOMMU grouping semantics.
- Global/static state (`asus_hides_smbus`, `via_vlink_dev_lo/hi`, `asus_rcba_base`, `pci_apply_fixup_final_quirks`) means ordering matters; comments explicitly note hotpluggable-device quirks must not be `__init`.
- Reset and ACS “capability emulation” paths are high-impact for VFIO/IOMMU isolation: they improve usability but can reduce hardware isolation guarantees if misapplied.

Study notes:
- Read this file by subsystem, not top-to-bottom: dispatcher/init, resource/BAR quirks, interrupt/MSI quirks, reset quirks, DMA alias quirks, ACS quirks, PM/ASPM quirks.
- The `DECLARE_PCI_FIXUP_*` registrations are as important as the function bodies because pass timing determines whether the quirk affects enumeration, driver binding, or resume behavior.
- Many helper functions are generic patterns reused by many entries: `quirk_io_region()`, `quirk_disable_msi()`, `quirk_no_bus_reset()`, `quirk_no_pm_reset()`, `quirk_d3hot_delay()`, `pci_acs_ctrl_enabled()`.
