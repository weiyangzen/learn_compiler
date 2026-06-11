# Research: sources/bpf-next/drivers/spi/spi-hisi-sfc-v3xx.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-hisi-sfc-v3xx.c`
- Purpose: HiSilicon v3xx SPI NOR flash controller driver implementing `spi-mem` operations for standard/dual/quad flash access.
- Important symbols/config: `struct hisi_sfc_v3xx_host` tracks register base, IRQ/completion, address mode, and command buffer size. `hisi_sfc_v3xx_io_modes` maps SFDP x-y-z buswidth tuples to controller encodings; `adjust_op_size()` enforces aligned bounded transfers; `supports_op()` validates buswidths and address width; `generic_exec_op()` optionally uses IRQ completion, command/data buffer helpers, and `start_bus()`.
- Dependencies/integration: integrates as a `spi_controller_mem_ops` provider; relies on ACPI IDs and DMI quirks to set `buswidth_override_bits` on specific Huawei systems.
- Risks: controller address width must match hardware global config exactly; data buffer accesses require 32-bit-safe packing/unpacking; IRQ path sets a stack completion pointer and synchronizes IRQ afterward, so sequencing bugs would be painful.
- Study notes: this is a clean `spi-mem` implementation with strong op sanitization and careful handling of unaligned command buffers.
