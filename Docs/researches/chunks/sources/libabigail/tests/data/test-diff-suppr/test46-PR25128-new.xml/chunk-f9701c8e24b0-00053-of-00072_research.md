## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

Purpose: this is a libabigail ABI XML fixture, not executable code. The visible chunk records 64-bit `abi-instr` entries for Android common kernel compilation units and their exported ABI surface: struct/union/enum layouts, type references, function prototypes, global variables, ELF symbol IDs, source file paths, and line/column metadata.

Important configuration and format details:
- ABI instructions use `version='1.0'`, `address-size='64'`, and mostly `language='LANG_C89'`.
- Types are connected through `type-id-*` references; pointer, qualified, array, function, struct, union, and enum declarations are all explicit.
- Struct layout is ABI-relevant: `size-in-bits` and `layout-offset-in-bits` are recorded for members.
- Exported symbols are tied to `elf-symbol-id`, e.g. `hid_open_report`, `of_find_property`, `ion_alloc`, `mbox_send_message`, `devfreq_add_device`.

Major visible ABI areas:
- HID core/input/debug/raw/USB: declares HID structs such as `hid_report`, `hid_field`, `hid_usage`, `hid_driver`, `hid_ll_driver`, plus many exported functions for parsing reports, input events, driver registration, low-level hardware open/close/start/stop, quirks, raw HID, and debug dumping.
- Device tree / OF subsystem: includes `of_phandle_iterator`, `of_dev_auxdata`, PCI range structs, reserved memory structs, and many exported APIs for node/property lookup, phandle parsing, address translation, IRQ mapping, platform population, graph endpoints, FDT unflattening, MDIO/PHY helpers, and reserved memory attachment.
- Android Ion staging allocator: defines `ion_buffer`, `ion_heap`, `ion_heap_ops`, `ion_heap_type`, and exported allocation, free, heap registration/removal, buffer zeroing, and heap map/unmap functions.
- Mailbox subsystem: defines `mbox_chan`, `mbox_controller`, `mbox_chan_ops`, `mbox_client`; exports channel request/free, send/flush, txdone/rx notification, controller registration, and devm-managed variants.
- Hardware spinlock subsystem: defines `hwspinlock_device` and `hwspinlock_ops`; exports trylock/timeout/unlock, OF lookup, register/unregister, request/free, and devm-managed APIs.
- Devfreq subsystem: exports device add/remove, monitor lifecycle, suspend/resume, governor registration, OPP notifier integration, generic notifier registration, and devm-managed wrappers.
- Extcon subsystem begins near the end: defines `extcon_dev`, `extcon_cable`, `extcon_property_value`; visible exports include register, sync, get/set state, and get/set property.

Dependencies and integration role:
- This XML depends on stable internal `type-id` references across the file; changing or deleting one declaration can invalidate later references.
- It models kernel-header ABI dependencies such as HID, OF, platform device, resource, PHY, mailbox, hwspinlock, devfreq, and extcon types.
- As test data under `tests/data/test-diff-suppr`, its integration role is to feed libabigail diff/suppression tests with a large “new” ABI corpus containing real-world Linux kernel ABI shapes.

Risks:
- The chunk is only a partial view; earlier/later `type-id` definitions may be required to fully resolve many referenced types.
- Absolute source paths like `/ws/android/kernel/aosp/common-mainline/common/...` are embedded test fixture data; tooling should treat them as ABI metadata, not local filesystem paths.
- Layout-sensitive fields make this fixture fragile to accidental reformatting or regeneration with different compiler/debug-info settings.
- Anonymous unions appear with generated names such as `__anonymous_union__1` and `__anonymous_union__2`; name instability can affect textual comparisons if the fixture is regenerated differently.
- The file is very large generated XML, so manual edits risk breaking referential consistency.

Study notes:
- Read this as ABI IR: follow `function-decl`, `class-decl`, `enum-decl`, and `pointer-type-def` references rather than expecting source-level implementation bodies.
- For behavioral meaning, focus on exported symbol names and signatures; for ABI compatibility, focus on struct sizes, member offsets, pointer/function types, enum values, and ELF symbol IDs.
- Because this is a “new” fixture, useful comparisons require the matching “old” fixture or suppression specification, which is not visible in this chunk.
