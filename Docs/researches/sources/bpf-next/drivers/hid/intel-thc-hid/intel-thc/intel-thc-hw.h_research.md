# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-hw.h

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-hw.h`
Purpose: hardware definition header for Intel THC. It provides MMIO register offsets, bit masks, field layouts, timing constants, opcode enums, SPI/I2C mode enums, and LTR-related constants.

Important symbols/configuration: all `THC_M_PRT_*` and `THC_M_CMN_*` register definitions, interrupt status/enable bits, PIO opcodes in `enum thc_pio_opcode`, SPI I/O mode and divider enums, I2C sub-IP register map, and timeout constants like `THC_PIO_DONE_TIMEOUT_US`.

Dependencies: only kernel `bits.h`; this file is the shared hardware contract consumed by both device and DMA code.

Integration role: central source of truth for bitfield packing/unpacking with `FIELD_PREP()`/`FIELD_GET()`. Any THC behavior analysis depends on this file because the C implementation is mostly sequences of register writes defined here.

Risks: many fields are overloaded into reused registers, especially `THC_M_PRT_SPI_ICRRD_OPCODE_OFFSET`, which serves both SPI opcode programming and I2C Rx feature control in the implementation. Misreading those dual-purpose fields would lead to incorrect interpretation of configuration paths.

Study notes: the comments are unusually valuable for hardware semantics, especially SPI divider behavior, interrupt-cause formatting for HIDSPI, and PRD address shifting. Keep the offset split in mind: “common” regs include `0x10..0x14`, while port/MMIO regs start at `0x1000`.
