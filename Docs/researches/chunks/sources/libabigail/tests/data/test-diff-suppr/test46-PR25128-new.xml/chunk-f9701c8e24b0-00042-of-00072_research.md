## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABIXML corpus for a libabigail `test-diff-suppr` fixture, representing the “new” side of an ABI comparison. The visible chunk records 64-bit C ABI metadata for Android common-mainline kernel objects, with declarations, layouts, exported ELF symbols, variables, typedefs, pointers, and function types.

**Important symbols/configuration:** The chunk is dominated by kernel subsystem ABI entries:
- `regmap` family: `regmap_config`, `regmap_range_cfg`, `regmap_field`, `reg_field`, and exported APIs such as `__regmap_init`, `regmap_write`, `regmap_read`, `regmap_update_bits_base`, `regcache_sync`, bus initializers for I2C/SPI/MMIO, and IRQ helpers.
- Bus/device layouts: `i2c_client`, `spi_device`, `spi_controller`, `spi_message`, `spi_transfer`, `spi_statistics`.
- Other exported subsystem APIs: `platform_msi_domain_alloc_irqs`, `arch_set_freq_scale`, loop transfer registration, MFD add/remove helpers, syscon regmap lookup helpers, dma-buf export/attach/map/access APIs, dma-fence APIs, dma-resv APIs, and sync file helpers.
- ABI-relevant globals: tracepoints like `__tracepoint_dma_fence_emit`, operation tables such as `dma_fence_array_ops`, `dma_fence_chain_ops`, `seqno_fence_ops`, and globals like `cpu_topology`, `reservation_ww_class`.

**Dependencies/integration role:** The XML uses libabigail-style `abi-instr`, `class-decl`, `function-decl`, `var-decl`, `pointer-type-def`, `qualified-type-def`, and `function-type` records. Types are linked through `type-id-*` references, so this chunk depends on declarations earlier and later in the same XML for full interpretation. The absolute file paths point into `/ws/android/kernel/aosp/common-mainline/common/...`, but those source files are not present in the prompt.

**Risks:** This is generated ABI data, not hand-authored logic. Small edits to `type-id` references, member offsets, sizes, or `elf-symbol-id` fields can invalidate the fixture or change test meaning. Several bitfield-style offsets are non-monotonic or very small, which is normal for packed bitfields but easy to misread. Because this is a partial chunk, do not assume complete struct definitions or all exported symbols are visible.

**Study notes:** Read this as an ABI snapshot rather than source behavior. The most important details are exported symbol signatures, struct sizes, member offsets, pointer/const qualification, and symbol names. For diff-suppression tests, fields like source filepath, line/column, visibility, binding, address size, and `elf-symbol-id` are likely just as significant as the C-like declarations themselves.
