## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

**Purpose:** Partial ABI XML fixture for libabigail diff/suppression tests. The chunk records C ABI artifacts as `<abi-instr>` blocks: type declarations, layout offsets, function signatures, variables, pointer/qualified typedefs, and ELF symbol IDs. It is data, not executable source.

**Important Symbols And Configuration:**
- Uses 64-bit ABI metadata throughout visible blocks: `address-size='64'`, `language='LANG_C89'`.
- Firmware interfaces:
  - SCPI/SCMI structs and exported APIs: `get_scpi_ops`, `scmi_driver_register`, `scmi_driver_unregister`, `scmi_protocol_register`, `scmi_protocol_unregister`.
  - EFI global and services ABI: global `efi`, `efi_system_table_t`, `efi_runtime_services_t`, `efi_boot_services_t`, `efi_memory_map`, EFI variable/capsule functions such as `efivar_validate`, `efivars_register`, `efi_capsule_supported`, `efi_capsule_update`.
- HID subsystem ABI:
  - Major structs: `hid_device`, `hid_driver`, `hid_ll_driver`, `hid_report`, `hid_field`, `hid_usage`, `hid_input`.
  - Exported APIs include parsing, report I/O, driver registration, matching, and lifecycle functions such as `hid_parse_report`, `hid_input_report`, `hid_add_device`, `hid_allocate_device`, `__hid_register_driver`, `hid_unregister_driver`.
- Device tree / Open Firmware ABI:
  - Core node/property helpers: `of_find_property`, `of_get_property`, `of_find_node_by_path/name/type`, `of_parse_phandle*`, `of_match_node`.
  - Platform/device helpers: `of_device_register`, `of_platform_populate`, `devm_of_platform_populate`.
  - Property/address/IRQ helpers: `of_property_read_*`, `of_translate_address`, `of_address_to_resource`, `of_irq_parse_one`, `of_irq_get`.
  - Network/MDIO helpers: `of_get_mac_address`, `of_mdiobus_register`, `of_phy_connect`, fixed-link helpers.
- ABI layout is explicit: every struct member has `layout-offset-in-bits`, and many structs expose exact `size-in-bits`.

**Dependencies And Cross-References:**
- The XML references Linux kernel source/header paths such as `include/linux/efi.h`, `include/linux/hid.h`, `include/linux/of.h`, `drivers/firmware/efi/vars.c`, and `drivers/of/base.c`.
- Many `type-id-*` references point to definitions outside this chunk, so primitive types and some referenced structs are only partially resolvable here.
- Function pointer-heavy structs depend on precise typedef/pointer relationships, especially EFI service tables, SCMI ops tables, HID driver callbacks, and OF parser callbacks.

**Integration Role:**
- This file acts as an ABI corpus for testing libabigail behavior, especially symbol/type comparison and suppression handling.
- The visible chunk stresses large, real-world kernel ABI surfaces: nested structs, anonymous structs/unions, callback tables, exported globals, const-qualified pointers, and many cross-translation-unit type references.
- The `elf-symbol-id` attributes tie declarations to exported binary symbols, making it relevant for ABI diff tooling rather than normal compilation.

**Risks / Fragile Areas:**
- Manual edits are high risk: changing `type-id` links, offsets, sizes, or function parameter ordering can invalidate the ABI graph.
- The chunk is partial: it starts mid-`arm_scpi` block and ends mid-`reserved_mem`, so conclusions about the full XML document, root metadata, or complete type graph should not be made from this view alone.
- Anonymous structs/unions and callback typedef chains are especially fragile for diff tools because small type identity changes may cascade.
- Kernel ABI layouts shown here are architecture-sensitive; the visible data is specifically 64-bit.

**Study Notes:**
- Read each `<abi-instr path='...'>` as one translation unit’s ABI contribution.
- For ABI-diff reasoning, track three things together: exported symbol declarations, referenced public structs, and exact layout offsets.
- HID and OF sections are useful examples of broad subsystem ABI surfaces: many exported helpers share central opaque-ish types like `hid_device *` and `device_node *`.
- EFI sections are useful for studying table-based firmware ABIs where struct layout and callback signatures are the contract.
