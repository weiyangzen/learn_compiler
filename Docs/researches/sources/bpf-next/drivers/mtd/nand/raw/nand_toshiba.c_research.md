# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_toshiba.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_toshiba.c`
- Purpose/integration: Toshiba manufacturer layer covering BENAND on-die ECC handling, Toshiba-specific ID decoding, and per-model interface/timing quirks.
- Important symbols/deps: `toshiba_nand_benand_eccstatus()`, `toshiba_nand_benand_init()`, `toshiba_nand_decode_id()`, model-specific `*_choose_interface_config()` and `*_init()` helpers, all wired through `toshiba_nand_manuf_ops`. Uses `nand_exec_op()` for BENAND ECC-status command `0x7A`, `onfi_fill_interface_config()`, `nand_choose_best_sdr_timings()`, and `mtd_set_pairing_scheme()`.
- Risks/study notes: BENAND fallback status handling only approximates corrected-bit counts when detailed ECC-status reads are unavailable. Several behaviors are exact-model matches, including scrambling/pairing for `TC58TEG5DCLTA00` and custom timing patches for `TH58NVG2S3HBAI4`/`TH58NVG3S0HBAI4`.
