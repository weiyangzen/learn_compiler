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

## `sources/bpf-next/drivers/pci/rebar.c`

Purpose: PCI core support for the PCIe Resizable BAR extended capability, including size encoding/decoding, capability discovery, current/max size queries, config-space programming, and coordination with kernel resource bookkeeping.

Important symbols/configuration:
- `PCI_REBAR_MIN_SIZE` defines the spec baseline as `1MB`.
- `pci_rebar_bytes_to_size()` and `pci_rebar_size_to_bytes()` convert between byte counts and spec-encoded REBAR sizes; the encode path rounds up to a power of two and clamps to at least `1MB`.
- `pci_rebar_init()` caches the REBAR extended capability offset in `pdev->rebar_cap`.
- `pci_rebar_find_pos()` walks REBAR control blocks, including SR-IOV VF REBAR via `pci_iov_vf_rebar_cap()` and `pci_resource_num_to_vf_bar()`.
- Query/set API surface:
  - `pci_rebar_get_possible_sizes()`
  - `pci_rebar_size_supported()`
  - `pci_rebar_get_max_size()`
  - `pci_rebar_get_current_size()`
  - `pci_rebar_set_size()`
  - `pci_restore_rebar_state()`
  - `pci_resize_resource_set_size()`
  - `pci_resize_resource()`
- There is a hardcoded AMD/ATI Sapphire RX 5600 XT BAR0 capability fixup in `pci_rebar_get_possible_sizes()` for an invalid capability word.

Dependencies/integration role:
- Depends on PCI config-space helpers, SR-IOV helpers, resource APIs, and host-bridge policy via `pci_find_host_bridge(dev->bus)->preserve_config`.
- `pci_resize_resource()` is the higher-level integration point: it refuses operation if firmware resource assignments must be preserved, if memory decoding is still enabled, or if the requested size is unsupported, then delegates actual reallocation to `pci_do_resource_release_and_resize()`.
- `pci_restore_rebar_state()` reconstructs hardware REBAR state from kernel resource sizes, which ties suspend/resume or reset recovery to resource bookkeeping consistency.

Risks:
- REBAR changes are unsafe while memory decoding is enabled; the file explicitly guards this.
- Size conversion assumes power-of-two granularity and minimum 1MB; callers passing arbitrary byte counts will be rounded up, not preserved exactly.
- VF BAR resizing multiplies by total VF count in `pci_resize_resource_set_size()`, so mistakes affect aggregate SR-IOV aperture sizing.
- The AMD special-case fix means capability data may be sanitized rather than trusted raw; tooling that expects exact config-space reflection should note that.

Study notes:
- The core distinction is between “hardware capability discovery” (`*_get_possible_sizes`, `*_get_current_size`) and “kernel resource model updates” (`pci_resize_resource_set_size`, `pci_resize_resource`).
- The file only programs REBAR control registers and resource sizes; bridge window rebalance/allocation is delegated elsewhere.

## `sources/bpf-next/drivers/pci/remove.c`

Purpose: teardown path for PCI devices and buses. It separates “stop/unbind” from “destroy/remove,” handles child buses depth-first, and cleans up sysfs/proc/OF, DOE/IDE/TSM state, resources, and host-bridge bookkeeping.

Important symbols/configuration:
- `pci_free_resources()` releases any resource whose `parent` is still linked.
- `pci_stop_dev()` is the logical stop/unbind phase: disable PME activity, check the “added” state, release driver binding, detach proc/sysfs entries, and remove OF node association.
- `pci_destroy_dev()` is the structural removal phase: mark removed once, tear down DOE/NPEM/TSM/IDE/ASPM state, `device_del()`, remove from bus list under `pci_bus_sem`, free resources, and drop the final device reference.
- `pci_stop_bus_device()` and `pci_remove_bus_device()` recurse through subordinate buses. Stop uses `list_for_each_entry_safe_reverse()` specifically to handle SR-IOV PF/VF list mutation safely.
- Public entry points:
  - `pci_stop_and_remove_bus_device()`
  - `pci_stop_and_remove_bus_device_locked()`
  - `pci_stop_root_bus()`
  - `pci_remove_root_bus()`
  - `pci_remove_bus()`

Dependencies/integration role:
- Integrates with driver core (`device_release_driver`, `device_del`, `device_unregister`), proc/sysfs, Open Firmware hooks, SR-IOV device topology, DOE/NPEM/TSM/IDE helpers, ASPM, and generic PCI rescan/remove locking.
- Root-bus removal also coordinates host bridge lifecycle and, when enabled, generic PCI domain number release (`CONFIG_PCI_DOMAINS_GENERIC`).

Risks:
- Ordering is the whole point here: unbind must happen before structural deletion; children must be stopped/removed before parent buses/devices disappear.
- The code relies on state bits like `pci_dev_test_and_clear_added()` and `pci_dev_test_and_set_removed()` to make repeated removal safe; callers bypassing the intended API would risk double teardown.
- Resource release is shallow by design (`if (res->parent)`), so correctness depends on prior resource tree setup.

Study notes:
- “stop” and “remove” are intentionally distinct phases. That split is important for hot-remove, SR-IOV PF/VF teardown, and host bridge shutdown.
- Reverse iteration in `pci_stop_bus_device()` is a key subtlety; it is there solely because PF teardown can delete VFs and mutate the child list.

## `sources/bpf-next/drivers/pci/rom.c`

Purpose: generic PCI option ROM enable/map/size-detect/unmap helpers. It handles ROM BAR enable/disable, shadow-ROM exceptions, mapping into kernel virtual space, and scanning concatenated PCI ROM images to determine actual payload length.

Important symbols/configuration:
- `pci_enable_rom()` programs the ROM BAR with the resource-derived bus address and sets `PCI_ROM_ADDRESS_ENABLE`. It deliberately rewrites the address because some devices report zero when the ROM BAR is disabled.
- `pci_disable_rom()` clears only the ROM enable bit.
- `pci_get_rom_size()` parses the ROM in-place:
  - checks `0xAA55` image header
  - follows the pointer at offset `24` to the `PCIR` structure (`0x52494350`)
  - reads image length from `pds + 16` in 512-byte units
  - uses bit 7 of `pds + 21` as the last-image marker
  - stops at invalid headers or resource-window boundary
- `pci_map_rom()` ensures the ROM resource is assigned, enables decoding, `ioremap()`s the window, then shrinks the reported size to the true image size returned by `pci_get_rom_size()`.
- `pci_unmap_rom()` `iounmap()`s and restores ROM decode state unless the ROM was already permanently enabled.

Dependencies/integration role:
- Uses PCI resource assignment and host-bridge bus/resource translation (`pcibios_resource_to_bus`), config-space access, and MMIO mapping.
- Callers get a best-effort ROM image view without having to understand shadow ROM vs actual ROM BAR details.

Risks:
- Enabling ROM decode may interfere with MMIO/register decodes on devices sharing address decoders; the file comment calls this out explicitly.
- Size probing trusts ROM internal structures enough to walk chained images, but clamps to the allocated resource window because some ROMs report bad sizes.
- The return convention is slightly old-style: `pci_enable_rom()` returns `-1` for “no ROM flags” instead of a structured errno.

Study notes:
- The logic distinguishes “PCI window size” from “actual ROM image size”; callers that copy the ROM should use the returned adjusted `*size`.
- Shadow ROMs short-circuit both enable and disable paths, so ROM access semantics differ depending on `IORESOURCE_ROM_SHADOW`.
