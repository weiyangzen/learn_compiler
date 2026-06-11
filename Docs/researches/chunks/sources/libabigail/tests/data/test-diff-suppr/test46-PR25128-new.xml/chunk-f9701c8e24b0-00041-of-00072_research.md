## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is a partial `libabigail` ABI XML corpus file, apparently representing the “new” ABI side for a suppression/diff test. It serializes DWARF-like ABI information for an Android common-mainline kernel build: each `<abi-instr>` maps one source translation unit to exported variables, functions, types, struct layouts, enum values, and ELF symbol IDs.

Important visible content centers on Linux driver-core and power-management ABI:

- `drivers/base/driver.c`: exports driver iteration, lookup, registration, sysfs file creation/removal; defines `struct driver_attribute` and callback function types.
- `drivers/base/class.c`: exports class registration/lifecycle, class device iteration/search, class interfaces, class compatibility links; defines `class_attribute`, `class_dev_iter`, `class_interface`, `class_compat`.
- `drivers/base/platform.c`: exports platform device/resource/IRQ helpers, platform driver registration/probing/bundling, and global `platform_bus`, `platform_bus_type`; defines `platform_device_info` and `platform_driver` layouts.
- `drivers/base/devres.c`: exports managed resource allocation, lookup, grouping, release, managed memory/string/page/percpu helpers; defines `dr_release_t`, `dr_match_t`, and callback signatures.
- `drivers/base/property.c` and `swnode.c`: expose firmware-node/device-property APIs, graph traversal, software node registration/removal, property duplication/freeing, and `dev_dma_attr`.
- `drivers/base/power/*`: exposes PM generic callbacks, runtime PM state helpers, QoS APIs, wake IRQ management, wakeup source APIs, clock PM helpers, and device power-domain attach/detach.
- `firmware_loader/main.c`: defines `struct firmware` and request/release APIs including sync, direct, cache, buffer, and async variants.
- `regmap/regmap.c`: begins a large ABI description for `struct regmap`, `struct regmap_bus`, cache/access-table types, endian/cache enums, and many internal callback typedefs.

The XML is ABI-tooling data, not executable implementation. Its key configuration is structural: `address-size='64'`, `language='LANG_C89'`, source `path` attributes, `type-id-*` references, member `layout-offset-in-bits`, `size-in-bits`, and `elf-symbol-id`. These fields are what ABI diff/suppression tests depend on.

Dependencies are represented by type references rather than includes. Many APIs depend on common kernel driver-core types such as `struct device`, `struct bus_type`, `struct class`, `struct platform_device`, `struct fwnode_handle`, `struct notifier_block`, `struct generic_pm_domain`, `struct resource`, and regmap/cache abstractions. Callback signatures are ABI-significant because they encode parameter and return types for function pointers embedded in public structs.

Integration role: this file is likely consumed by libabigail tests to compare ABI XML before/after a change and validate suppression behavior for PR25128. The visible section contributes exported Linux kernel ABI surfaces and struct layouts that `abidiff` can match against symbol/type changes.

Risks and study notes:

- This is a partial chunk: it starts mid-element and ends inside `regmap` type declarations, so XML validity and full test intent cannot be assessed here.
- Many `type-id-*` targets are outside the chunk; avoid resolving concrete C names unless visible nearby.
- Struct layout offsets and sizes are the most fragile data. Any edit that changes `size-in-bits`, member order, offsets, enum values, or callback signatures can alter expected ABI diff output.
- Exported globals/functions with `elf-symbol-id` are especially important for test behavior; removing or renaming them changes symbol-level ABI.
- Several APIs have lifecycle coupling visible from names alone: register/unregister, create/destroy, add/remove, get/put, enable/disable. ABI tests may not check runtime correctness, but these pairs help understand why the symbols appear together.
