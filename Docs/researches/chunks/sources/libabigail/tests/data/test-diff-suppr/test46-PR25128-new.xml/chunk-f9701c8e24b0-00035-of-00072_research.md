## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABIXML test fixture describing exported ABI from an Android/common Linux kernel build. This chunk records type graphs, layout offsets, function declarations, and ELF symbol bindings used by libabigail diff/suppression tests.

**Important symbols/configuration:**
- Serial core exports: `uart_set_options`, `uart_add_one_port`, `uart_register_driver`, `uart_remove_one_port`, modem/CTS/DCD helpers, console parsing/write helpers.
- 8250 serial ABI: `struct uart_8250_port`, `uart_8250_dma`, `uart_8250_ops`, `uart_8250_em485`; functions such as `serial8250_register_8250_port`, `serial8250_do_startup`, DMA helpers, PCI helpers, and `fsl8250_handle_irq`.
- Serdev ABI: `serdev_device`, `serdev_controller`, controller/device ops structs, parity enum, allocation/add/open/write/configuration APIs.
- Random/misc/hwrng ABI: `random_ready_callback`, `get_random_bytes`, `get_random_u32/u64`, entropy injection functions, `miscdevice`, `hwrng` registration APIs.
- IOMMU ABI: `iommu_domain`, fault/page-response structs, reservation/feature enums, SVA structs, group/domain/map/unmap/fault/fwspec APIs, DMA cookie helpers, IO page-table ops/configuration, IOVA allocator/cache structs.
- Tracepoint variables for IOMMU events: `__tracepoint_add_device_to_group`, `__tracepoint_map`, `__tracepoint_io_page_fault`, etc.
- Chunk ends inside DRM CRTC helper ABI with large DRM structs such as `drm_encoder`, `drm_device`, and partially visible `drm_driver`.

**Dependencies:** The XML depends heavily on stable `type-id-*` references across the full file. Visible ABI entries reference Linux kernel headers under `include/linux`, `include/uapi/linux`, `include/drm`, and driver sources under `drivers/tty`, `drivers/char`, `drivers/iommu`, and `drivers/gpu/drm`.

**Integration role:** This fixture supplies the “new” ABI side for a libabigail regression/suppression test. The serialized declarations let tests compare symbol presence, function signatures, struct sizes, member offsets, enums, pointer/function types, and variable exports without rebuilding the kernel.

**Risks:**
- The chunk starts and ends mid-document, so local edits can break cross-file `type-id` consistency.
- Struct layout data is ABI-sensitive; changing member offsets, sizes, enum values, or function signatures changes expected diff behavior.
- Many declarations are declaration-only or refer to type IDs defined outside this chunk, so conclusions about full semantics require the surrounding XML.
- Large generated fixtures are brittle: whitespace is less important than ID references and exact declaration attributes.

**Study notes:** Treat this as generated ABI metadata, not handwritten source. When studying failures, map each `<abi-instr path=...>` to its exported functions and public structs, then inspect whether the diff concerns symbol removal/addition, type layout drift, or suppression matching.
