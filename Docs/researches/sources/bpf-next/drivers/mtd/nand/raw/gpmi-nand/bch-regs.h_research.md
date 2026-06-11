# Research: sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/bch-regs.h

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/bch-regs.h`
- Purpose: register and bitfield definitions for the Freescale BCH block used by the GPMI NAND driver.
- Important symbols/config: control/status register offsets (`HW_BCH_CTRL`, `HW_BCH_STATUS0`, layout registers), interrupt bits, and layout field encoders such as `BF_BCH_FLASH0LAYOUT0_*` and `BF_BCH_FLASH0LAYOUT1_*`.
- Integration role: lets `gpmi-nand.c` program BCH page geometry and interrupts without open-coded shifts/masks.
- Dependencies: expects `GPMI_IS_MX6(x)` to be available for MX6-vs-older field-width differences; no standalone logic.
- Risks/study notes: layout field macros encode SoC-specific packing differences, especially ECC width and GF14 flags; misuse would corrupt BCH geometry programming rather than fail loudly.
