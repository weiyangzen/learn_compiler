# Research: sources/bpf-next/drivers/spi/spi-amd.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-amd.c`
- Purpose: common AMD SPI controller implementation for platform ACPI variants and HID2-style PCI-backed hardware, supporting both generic SPI messages and spi-mem operations.
- Important symbols: `struct amd_spi_freq` frequency table; controller versions `AMD_SPI_V1`, `AMD_SPI_V2`, `AMD_HID2_SPI`; FIFO/index-mode helpers; HID2 DMA helpers for large flash reads/writes.
- Core logic: generic SPI message path uses `transfer_one_message` and controller FIFO/register programming; spi-mem path validates ops in `supports_op()`, clamps size in `adjust_op_size()`, and executes through index mode or HID2 DMA mode depending on hardware/opcode.
- Dependencies: ACPI IDs, optional platform MMIO or PCI-provided remap address, DMA-coherent buffer for HID2, spi-mem core, runtime polling helpers.
- Integration role: shared functional core for AMD SPI master support; `amd_spi_probe_common()` registers the controller and optionally enables HID2 DMA facilities.
- Risks: many helpers ignore return values from lower-level execution/polling in write/read routines, so some failure propagation is weak. HID2 path is opcode-specific and size-limited; 4-byte-address handling is only explicitly toggled for `AMD_SPI_V2`. Generic FIFO path assumes the first TX byte is the opcode.
- Study notes: `mem_caps.per_op_freq = true` is significant; per-op speed switching is part of the contract. HID2 path uses a single coherent buffer for both read and write command framing plus payload.
