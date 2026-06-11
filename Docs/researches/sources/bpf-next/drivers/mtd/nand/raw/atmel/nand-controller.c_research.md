# Research: sources/bpf-next/drivers/mtd/nand/raw/atmel/nand-controller.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/atmel/nand-controller.c`
- Purpose: main Atmel/Microchip raw NAND controller driver, covering older SMC-based controllers and newer HSMC/NFC-based controllers, with DT probing, chip enumeration, timing setup, DMA/PIO transfers, and PMECC-backed page read/write paths.
- Important symbols: `struct atmel_nand_controller[_caps|_ops]` abstracts per-SoC behavior; `struct atmel_nand`/`struct atmel_nand_cs` model per-chip/per-CS state; `struct atmel_hsmc_nand_controller` adds NFC SRAM, IRQ/completion, and command state in `struct atmel_nfc_op`.
- Command/data path: SMC controllers execute generic `nand_operation` instructions directly (`atmel_smc_nand_exec_instr()`), while HSMC uses `nand_op_parser` patterns and packages command/address/data into NFC register transactions via `atmel_nfc_exec_op()`.
- ECC integration: `atmel_nand_pmecc_*` and `atmel_hsmc_nand_pmecc_*` wire PMECC into page I/O; `atmel_nand_pmecc_init()` chooses ECC strength/sector size from DT or NAND requirements, allocates a PMECC user, sets BCH mode, and assigns large-page OOB layout.
- Timing/configuration: `atmel_smc_nand_prepare_smcconf()` converts SDR NAND timings into SMC/HSMC cycle/setup/pulse fields, handles ONFI timing edge cases (`tADL`, `tRHZ`, `tREA`), and enables 16-bit mode / native R/B routing where applicable.
- Dependencies: Linux NAND core (`nand_scan`, op parser, OOB layout APIs), syscon/regmap for SMC/HSMC and EBI CSA, DMAEngine, GPIO descriptors, DT parsing, and `pmecc.h`.
- Integration role: platform driver `atmel-nand-controller` chooses capability tables from OF match data and legacy-DT heuristics, initializes clocks/syscon/DMA, then registers one or more MTD devices from child NAND nodes or old single-device bindings.
- Risks/study notes: legacy binding support mutates behavior based on DT properties and child compatibility; DMA falls back silently to CPU I/O on failures; HSMC optimized page reads require native R/B wiring; `at91sam9263-ebi1` path mutates `ebi_csa->offs` from matched static data, which is worth reviewing for shared-data safety assumptions.
