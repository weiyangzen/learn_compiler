## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

Partial XML ABI corpus for libabigail test data. This chunk is not implementation code; it is an ABI description containing `<abi-instr>` entries, type declarations, exported variables, and exported function declarations for an Android common kernel build. The file is likely consumed by libabigail tests as the “new” ABI side for a diff/suppression scenario.

**Purpose**

Captures exported ABI surface for multiple kernel translation units, mainly PCI core/controller code, HDMI infoframe helpers, and the beginning of backlight/framebuffer structures. The XML records symbol names, source file paths, line/column locations, type IDs, sizes, layout offsets, enum values, and ELF symbol IDs.

**Important visible ABI areas**

- PCI probe/host/remove/core/search/resource/IRQ/VPD/MSI APIs:
  - Bus scanning and root bus creation: `pci_scan_slot`, `pci_scan_child_bus`, `pci_create_root_bus`, `pci_host_probe`, `pci_scan_root_bus`, `pci_scan_bus`, `pci_rescan_bus`.
  - Hotplug/removal: `pci_lock_rescan_remove`, `pci_unlock_rescan_remove`, `pci_hp_add_bridge`, `pci_remove_bus`, `pci_stop_and_remove_bus_device`, `pci_remove_root_bus`.
  - Device enable/power/reset/resources: `pci_enable_device`, `pci_disable_device`, `pci_set_power_state`, `pci_save_state`, `pci_restore_state`, `pci_reset_function`, `pci_request_region(s)`, `pci_release_region(s)`.
  - Capability lookup: `pci_find_capability`, `pci_find_ext_capability`, `pci_find_ht_capability`.
  - Driver registration/matching: `pci_add_dynid`, `pci_match_id`, `__pci_register_driver`, `pci_unregister_driver`, `pci_dev_get`, `pci_dev_put`.
  - MSI/MSI-X: `pci_enable_msi`, `pci_disable_msi`, `pci_enable_msix_range`, `pci_alloc_irq_vectors_affinity`, `pci_free_irq_vectors`, `pci_msi_create_irq_domain`.
  - VPD: `pci_read_vpd`, `pci_write_vpd`, `pci_set_vpd_size`, `pci_vpd_find_tag`, `pci_vpd_find_info_keyword`.

- Important PCI-related types/enums:
  - `pci_bus_region`, `pci_saved_state`, `pci_cap_saved_data`.
  - `pcie_reset_state`, `pci_bus_speed`, `pcie_link_width`, `pci_lost_interrupt_reason`, `pci_fixup_pass`.
  - MSI structs: `msix_entry`, `msi_domain_info`, `msi_domain_ops`, `msi_alloc_info`.

- DesignWare PCIe controller ABI:
  - Main structs: `dw_pcie`, `pcie_port`, `dw_pcie_ep`, `dw_pcie_host_ops`, `dw_pcie_ep_ops`, `dw_pcie_ops`.
  - Endpoint controller structs: `pci_epc`, `pci_epc_ops`, `pci_epf_header`, `pci_epf_bar`, `pci_epc_features`, `pci_epc_mem`.
  - Exported helpers: `dw_pcie_find_capability`, `dw_pcie_find_ext_capability`, `dw_pcie_read`, `dw_pcie_write`, `dw_pcie_read_dbi`, `dw_pcie_write_dbi`, `dw_pcie_wait_for_link`, `dw_pcie_msi_init`, `dw_pcie_host_init`, `dw_pcie_host_deinit`, `dw_pcie_setup_rc`.

- HDMI ABI:
  - Structs/unions: `hdmi_avi_infoframe`, `hdmi_spd_infoframe`, `hdmi_audio_infoframe`, `hdmi_vendor_infoframe`, `hdmi_drm_infoframe`, `hdmi_infoframe`, `hdmi_vendor_any_infoframe`.
  - Enums for HDMI metadata: infoframe type, colorspace, scan mode, colorimetry, aspect ratio, quantization, content type, audio coding/sample formats, HDR metadata.
  - Exported helpers follow a consistent lifecycle: `*_init`, `*_check`, `*_pack_only`, `*_pack`, plus generic `hdmi_infoframe_check`, `hdmi_infoframe_pack`, `hdmi_infoframe_log`, `hdmi_infoframe_unpack`.

- Backlight/framebuffer ABI begins at the end of the chunk:
  - `backlight_device`, `backlight_properties`, `backlight_ops`, `fb_info`.
  - Enums: `backlight_type`, `backlight_scale`.
  - The `fb_info` declaration is truncated in this chunk, so its layout is incomplete here.

**Dependencies and type linkage**

The XML is heavily type-ID driven. Most function signatures reference prior or external `type-id-*` entries such as `type-id-5642` for PCI device pointers, `type-id-5634` for PCI bus pointers, `type-id-1815` for device pointers, and `type-id-1072` for resource pointers. Many referenced IDs are not defined in this chunk, so the full XML file is required for complete type resolution.

Several declarations come from headers while being emitted under implementation-unit `<abi-instr>` blocks, for example `include/linux/pci.h`, `include/linux/msi.h`, `include/linux/hdmi.h`, `include/linux/backlight.h`, `include/linux/fb.h`, and DesignWare PCIe headers.

**Integration role**

This chunk forms part of a regression fixture for ABI comparison. It gives libabigail enough structured ABI information to compare exported kernel symbols, function signatures, enum values, struct sizes, member offsets, pointer indirections, and function pointer layouts between “old” and “new” XML snapshots.

**Risks and caveats**

- The chunk starts and ends mid-file, so some surrounding ABI context and type definitions are unavailable.
- Type IDs are local to the XML corpus; notes should not treat them as stable semantic names outside this file.
- Struct layout entries are ABI-sensitive. Changes to member order, offsets, enum values, function pointer signatures, or exported symbol presence would affect diff results.
- Several structs include function pointers and opaque pointers; missing referenced type definitions limit semantic interpretation from this chunk alone.
- The visible `fb_info` declaration is truncated, so its complete ABI cannot be studied from this excerpt.

**Study notes**

Read this as generated ABI metadata, not hand-written source. The key thing to track is not function bodies, but the exported ABI surface: symbol names, parameter/return type IDs, struct sizes and offsets, enum numeric values, and source-location attribution. For test maintenance, preserve XML consistency across related `type-id` references and avoid editing a single declaration without checking all dependent pointer/function-type entries.
