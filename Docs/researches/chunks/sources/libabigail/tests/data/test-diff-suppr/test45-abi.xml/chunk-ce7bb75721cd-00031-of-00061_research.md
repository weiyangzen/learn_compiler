## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

Partial ABI corpus XML used by libabigail tests. This chunk records exported symbols, type layouts, function pointer signatures, enum values, and source locations for several Linux-kernel-derived translation units. It is test data rather than executable code; its main value is preserving ABI facts for diff/suppression behavior.

Important visible ABI areas:

- `drivers/iommu/iommu.c`: exported IOMMU API declarations such as `iommu_domain_alloc/free`, `iommu_attach_device`, `iommu_map`, `iommu_unmap`, fault-handler APIs, feature APIs, SVA APIs, and fwspec helpers. Signatures are expressed through `type-id-*` references.
- `drivers/iommu/iommu-traces.c`: global tracepoint variables from `include/trace/events/iommu.h`, including map/unmap and device/group/domain tracepoints.
- `drivers/iommu/dma-iommu.c`: DMA cookie helpers: `iommu_get_dma_cookie`, `iommu_get_msi_cookie`, `iommu_put_dma_cookie`, and reserved-region collection.
- `drivers/iommu/io-pgtable.c`: page-table ABI for `io_pgtable_ops`, `io_pgtable_cfg`, `iommu_flush_ops`, `io_pgtable_fmt`, and allocator/free functions. Layout offsets and sizes are explicitly encoded.
- `drivers/iommu/iova.c`: IOVA allocator/cache ABI including `iova_domain`, `iova`, `iova_fq`, `iova_rcache`, `iova_magazine`, and exported allocation/free/reserve/queue functions.
- `drivers/iommu/of_iommu.c`: `of_get_dma_window` declaration.
- `drivers/gpu/drm/drm_crtc_helper.c`: large DRM/KMS ABI surface, including `drm_device`, `drm_driver`, `drm_file`, `drm_mode_config`, `drm_encoder`, `drm_crtc`, `drm_connector`, framebuffer, mode, property, atomic, vblank, HDMI, I2C, and helper-function structs/enums.

Dependencies are represented by cross-referenced `type-id-*` nodes rather than XML includes. Many referenced IDs are defined outside this chunk, so some parameter and field concrete C types cannot be resolved from this view alone. The XML also embeds original source paths and line numbers, which are part of the ABI diagnostic/test fixture.

Integration role: this file likely feeds libabigail ABI comparison and suppression tests. The `abi-instr` blocks model compilation units, while `elf-symbol-id`, `mangled-name`, visibility, binding, size, layout offsets, and enum values provide the facts a diff engine compares.

Risks and maintenance notes:

- Any manual edit to sizes, offsets, enum values, function signatures, or `type-id` links can invalidate the ABI graph.
- Because this is a partial view, do not rename or deduplicate anonymous structs/unions from context not shown here.
- Bitfield-like boolean offsets in DRM atomic/CRTC structs appear as small bit offsets; these are ABI-sensitive.
- Large kernel structs such as `drm_mode_config`, `drm_connector`, and `iova_domain` are especially fragile because field order and padding are encoded directly.

Study notes: read this as a normalized ABI snapshot, not as source implementation. Track each `abi-instr path` as a compilation-unit boundary, each `class-decl` as a concrete layout contract, each `function-decl` as an exported symbol contract, and each `function-type` as a callback/signature dependency used by pointer fields.
