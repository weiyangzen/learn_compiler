## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial ABI XML corpus used by libabigail tests, not hand-written implementation code. It records 64-bit C ABI facts for many Linux kernel compilation units via `<abi-instr>` blocks, including exported functions, global variables, structs/unions/enums, typedefs, pointer types, function pointer signatures, field offsets, sizes, source file paths, line numbers, and `elf-symbol-id`s.

Important visible ABI areas include driver power management APIs (`pm_runtime_*`, `dev_pm_*`, wakeup sources), firmware loading (`request_firmware*`, `release_firmware`), memory notifiers, regmap core/cache/bus/IRQ/MMIO/I2C/SPI APIs, platform MSI allocation, arch topology globals, loop-device transfer registration, MFD/syscon helpers, dma-buf export/mapping/CPU-access APIs, dma-fence/fence-array/fence-chain/reservation/sync-file APIs, and the beginning of SCSI device type layout data.

Key ABI symbols and structures:
- `drivers/base/regmap/regmap.c` is the densest section, defining `struct regmap`, `regmap_config`, `regmap_bus`, `regmap_format`, `regcache_ops`, `reg_field`, and many exported APIs such as `__regmap_init`, `regmap_write`, `regmap_read`, `regmap_update_bits_base`, `regmap_async_complete`, and `regmap_parse_val`.
- `drivers/base/regmap/regmap-irq.c` captures IRQ chip integration structs like `regmap_irq_chip`, `regmap_irq`, `regmap_irq_chip_data`, plus add/remove/devm helpers.
- `drivers/dma-buf/*` sections expose dma-buf object lifecycle, attachment/map/unmap, CPU access, fence synchronization, reservation object handling, and sync-file conversion.
- Several ABI-relevant globals appear, including `cpu_topology`, tracepoints such as `__tracepoint_dma_fence_emit`, `dma_fence_array_ops`, `dma_fence_chain_ops`, `seqno_fence_ops`, and reservation lock-class globals.

Dependencies are represented through referenced Linux source/header paths, especially `include/linux/regmap.h`, `drivers/base/regmap/internal.h`, `include/linux/spi/spi.h`, `include/linux/firmware.h`, `include/uapi/linux/loop.h`, `include/linux/mfd/core.h`, and `include/scsi/scsi_device.h`. Many `type-id-*` references point outside or elsewhere in the XML, so this chunk cannot be read as a standalone schema.

Integration role: this file likely acts as a stable ABI fixture for libabigail diff/suppression tests. The data lets tooling compare exported symbol signatures, type layouts, enum values, struct member offsets, bitfields, and function pointer ABI across versions.

Risks and study notes:
- Treat the XML as generated ABI evidence; manual edits can easily desynchronize `type-id` references, offsets, sizes, and symbol metadata.
- Bitfield offsets appear in several structs, notably SPI, regmap IRQ, and SCSI layouts; these are high-risk ABI comparison points.
- Struct layouts such as `regmap`, `regmap_config`, `spi_controller`, `loop_device`, and `scsi_device` are large and sensitive to field insertion/reordering.
- Because this is only a chunk, do not infer root metadata, test intent, suppression rules, or complete type definitions beyond the visible declarations.
