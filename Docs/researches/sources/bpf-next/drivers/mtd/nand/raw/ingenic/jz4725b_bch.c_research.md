# Research: sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4725b_bch.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4725b_bch.c`
- Purpose: JZ4725B BCH engine provider implementing the `ingenic_ecc_ops` interface.
- Important symbols: register/bitfield macros for BCH control/status; `jz4725b_bch_reset()` validates `params`, programs encode/decode counts, and selects strength 8 via `BCH_BHCR_BSEL`; `jz4725b_calculate()` and `jz4725b_correct()` serialize access with `bch->lock`.
- Dependencies: built as a platform driver matched on `ingenic,jz4725b-bch`; relies on `ingenic_ecc_probe()` for common setup.
- Integration role: exported through DT phandles and consumed by `ingenic_nand_drv.c` via the shared abstraction.
- Risks: only strengths distinguishable via the single `BSEL` bit are handled here; parameter validation rejects oversize count fields but does not expose richer capability metadata. Error correction flips bits directly in `buf[(bit >> 3)]`, so correctness depends on hardware-reported bit numbering.
- Study notes: uses polling rather than interrupts for performance; parity readout handles non-word-aligned ECC byte counts carefully.
