# Research: sources/bpf-next/drivers/edac/altera_edac.h

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/altera_edac.h`
- Purpose: shared ABI-like header for `altera_edac.c`, defining register offsets, bit masks, hardware helper structs, and per-device private-data contracts.
- Important symbols: it encodes multiple hardware families in one place: Cyclone V SDRAM, Arria10 SDRAM/ECC manager/L2/OCRAM/common blocks, and Stratix10 ECC blocks. Core data contracts are `altr_sdram_prv_data`, `edac_device_prv_data`, `altr_edac_device_dev`, and `altr_arria10_edac`.
- Dependencies/integration: the `.c` file relies on these constants for raw MMIO/regmap programming and on the function-pointer fields for setup, memory allocation, IRQ handling, and debugfs injection file operations.
- Risks: this header is effectively the hardware contract. Incorrect masks or offsets would break status clearing, injection, or ECC enable checks across many subdrivers. It also mixes legacy and newer SoC generations, increasing the chance of accidental cross-family misuse.
- Study notes: `edac_device_prv_data` is the key abstraction to track; it explains why the `.c` file can share generic probe/handler logic across many ECC-protected peripheral memories.
