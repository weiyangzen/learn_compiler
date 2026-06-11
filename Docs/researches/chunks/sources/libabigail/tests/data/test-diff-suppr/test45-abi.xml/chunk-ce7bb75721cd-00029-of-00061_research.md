## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial libabigail ABI XML snapshot used as test data for ABI diff/suppression behavior. It records 64-bit C89 ABI instructions for multiple Linux kernel translation units, including exported ELF symbols, function signatures, type definitions, struct layouts, enum values, pointer/qualified aliases, and source file/line provenance.

Important visible ABI areas:

- Clock framework: `drivers/clk/*` entries expose provider lookup APIs, divider/fixed-rate/fixed-factor/gate/mux/fractional/GPIO registration APIs, and ops objects such as `clk_divider_ops`, `clk_gate_ops`, `clk_mux_ops`, `clk_fixed_rate_ops`.
- Hisilicon clock/reset: declares layout-bearing structs from `drivers/clk/hisilicon/clk.h`, including `hisi_clock_data`, `hisi_fixed_rate_clock`, `hisi_mux_clock`, `hisi_divider_clock`, `hisi_gate_clock`, plus exported registration helpers and reset controller init/exit APIs.
- DMA engine: `drivers/dma/dmaengine.c` records core ABI for `dma_chan`, `dma_device`, `dma_async_tx_descriptor`, `dma_slave_config`, capability enums, callback function types, and exported request/register/wait/unmap helpers.
- OF DMA: `drivers/dma/of-dma.c` defines `struct of_dma`, OF DMA controller/router registration, request, and xlate helpers.
- Qualcomm SoC: `cmd-db.c` exposes command DB query functions and `cmd_db_hw_type`; `rpmh.c` exposes RPMh write/flush/invalidate functions plus `rpmh_state` and `tcs_cmd`.
- Virtio: `virtio.c` records `struct virtio_driver` layout and device/driver registration, config, feature, freeze/restore APIs. `virtio_ring.c` records virtqueue buffer, kick, callback, vring creation/deletion, address access, and broken-device helpers.
- Regulator core: begins a large ABI section for `drivers/regulator/core.c`, including `regulator_dev`, `regulator_desc`, `regulator_config`, machine constraints, `regulator_ops`, consumer structs, and many exported consumer/provider APIs. The chunk ends mid-function-type, so this section is incomplete.

Dependencies and integration role:

- The file depends on libabigail’s ABI XML vocabulary: `<abi-instr>`, `<function-decl>`, `<class-decl>`, `<enum-decl>`, `<typedef-decl>`, `<pointer-type-def>`, `<function-type>`, and `type-id-*` cross-references.
- It models a 64-bit ABI (`address-size='64'`) and records C ABI properties such as symbol visibility, binding, ELF symbol IDs, object sizes, member bit offsets, enum values, and function pointer signatures.
- The `filepath`, `line`, and `column` metadata tie ABI entities back to kernel source/header locations, but the actual source implementations are not present in this chunk.
- As `tests/data/test-diff-suppr/test45-abi.xml`, its likely role is a fixture consumed by libabigail tests, especially tests that compare ABI XML and apply suppression rules.

Risks and study notes:

- This is generated ABI data, not hand-authored implementation; edits should preserve type-id referential integrity and XML structure.
- The chunk starts in the middle of a declaration and ends mid-declaration, so any analysis must treat it as incomplete.
- Many `type-id-*` references point outside the visible chunk; do not infer their exact C typedef names unless declared here.
- Struct layout offsets, bitfields, enum values, function parameter order, return types, and exported symbol names are the ABI-sensitive content.
- Kernel-style opaque declarations such as `struct device`, `struct gpio_desc`, and `struct regmap` appear as declaration-only or pointer-only dependencies, which is expected for ABI surfaces using opaque handles.
- The regulator section is especially layout-sensitive: it contains large public/internal structs, bitfield offsets, callback tables, and many exported functions, making it a likely high-value area for ABI diff suppression tests.
