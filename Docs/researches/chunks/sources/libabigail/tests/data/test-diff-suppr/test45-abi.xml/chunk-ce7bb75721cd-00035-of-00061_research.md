## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial XML ABI corpus, not executable code. It records libabigail-style ABI facts for many Linux kernel C translation units: `<abi-instr>` blocks, exported `<function-decl>`/`<var-decl>` symbols, struct/union/enum layouts, pointer/qualified/array types, function pointer types, source locations, and `elf-symbol-id` bindings.

Important visible areas:

- DRM TTM buffer-object ABI: `ttm_bo_init_reserved`, `ttm_bo_init`, `ttm_bo_create`, LRU helpers, memory placement helpers, mmap helpers, page allocation/DMA population, and structs like `ttm_lru_bulk_move`, `ttm_bo_kmap_obj`.
- Driver core ABI: `device_initialize`, `device_add`, `device_register`, `device_del`, `device_create*`, `device_link_*`, device matching helpers, logging functions, and internal layout snapshots like `device_private`, `subsys_private`, `driver_private`, `device_link`.
- Bus/class/platform/devres/property APIs: `bus_register`, `driver_register`, `class_create`, `platform_device_*`, `platform_driver_*`, `devm_*`, `device_property_*`, `fwnode_*`, `software_node_*`.
- Power-management ABI: generic PM callbacks, PM domain attach/detach, PM QoS request/notifier APIs, and runtime PM declarations beginning near the chunk end.

Dependencies are represented by `type-id-*` references, many of which are defined outside this chunk. The XML depends on libabigail’s ABI XML schema conventions and on previously declared kernel types such as `struct device`, `struct bus_type`, `struct platform_device`, `struct fwnode_handle`, list/kobject/kset types, notifier blocks, resources, and DMA/fence/TTM types.

Integration role: this file likely serves as test fixture input for ABI diff/suppression behavior. The `filepath`, `line`, `column`, layout offsets, sizes, function signatures, and `elf-symbol-id` fields give the ABI comparison engine enough information to match exported symbols and detect or suppress type/signature/layout changes.

Risks and caveats:

- This is a partial chunk: it starts mid-declaration and ends inside `drivers/base/power/runtime.c`, so type graph completeness cannot be verified here.
- Many `type-id-*` references are opaque in this view; avoid interpreting exact C types unless named in this chunk.
- The fixture is highly sensitive to generated XML details: source line numbers, anonymous type IDs, layout offsets, enum values, and exported symbol names.
- Several internal kernel structs are captured with precise bit offsets, including bitfield-like offsets such as `dead` at bit offset `7`; these are ABI-relevant in the fixture even if they look unusual in isolation.

Study notes: read each `<abi-instr path=...>` as one compiled source unit’s ABI contribution. For behavioral understanding, focus on symbol names and signatures; for ABI-diff behavior, focus on struct sizes, member offsets, enum values, pointer/function-type IDs, and `elf-symbol-id` linkage.
