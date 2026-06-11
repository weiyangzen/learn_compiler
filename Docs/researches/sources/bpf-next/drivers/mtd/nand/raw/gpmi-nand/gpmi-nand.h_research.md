# Research: sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-nand.h

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-nand.h`
- Purpose: shared type/macrology header for the GPMI NAND driver.
- Important symbols/config: `struct resources`, `struct bch_geometry`, `struct boot_rom_geometry`, `struct gpmi_devdata`, `struct gpmi_nfc_hardware_timing`, `struct gpmi_transfer`, and `struct gpmi_nand_data`; status constants and SoC classifier macros (`GPMI_IS_MX23`, `GPMI_IS_MX6`, etc.).
- Integration role: centralizes controller state layout used across probe, timing, DMA, ECC, and PM code in `gpmi-nand.c`.
- Dependencies: raw NAND core, platform device APIs, DMA mapping/engine types.
- Risks/study notes: fields like `ecc_for_meta`, `block_mark_*`, and `transfers[]` explain several non-obvious algorithms in the `.c` file; SoC-type macros gate register-field interpretation in both BCH and GPMI helpers.
