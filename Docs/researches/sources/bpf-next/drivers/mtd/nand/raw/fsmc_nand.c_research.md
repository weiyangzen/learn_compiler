# Research: sources/bpf-next/drivers/mtd/nand/raw/fsmc_nand.c

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/fsmc_nand.c`
- Purpose: ST FSMC NAND driver supporting direct and DMA data moves plus two hardware ECC schemes: older 1-bit Hamming and newer rev>=8 BCH8-style correction metadata.
- Important symbols/config: `struct fsmc_nand_data` tracks bank/MMIO windows, DMA channels, clock, controller, and per-device timing table; DT can set `bank-width`, `bank`, `nand-skip-bbtscan`, and raw timing bytes.
- Core logic: `fsmc_exec_op()` handles generic NAND ops over command/address/data apertures; `fsmc_setup_interface()` derives controller timings from SDR timings; ECC paths split between `fsmc_read_hwecc_ecc1()/fsmc_correct_ecc1()` and `fsmc_read_page_hwecc()/fsmc_bch8_correct_data()`.
- Integration role: probe maps named resources (`nand_data`, `nand_addr`, `nand_cmd`, `fsmc_regs`), optionally acquires DMA memcpy channels, scans NAND, and registers a single MTD device; suspend/resume reapply timings and reset NAND.
- Dependencies: AMBA-style ID decoding for revision gating, DMAEngine memcpy path, NAND software Hamming helper, raw NAND interface setup, clock API.
- Risks/study notes: DMA mode depends on `host->mode` but this file does not show where it is selected; BCH8 correction is tightly coupled to controller-specific ECC register packing; OOB layout support is limited to listed OOB sizes; erased-page handling in BCH path is heuristic (`count_written_bits`).
