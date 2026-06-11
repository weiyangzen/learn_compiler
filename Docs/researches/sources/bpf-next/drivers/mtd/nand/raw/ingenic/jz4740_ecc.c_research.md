# Research: sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4740_ecc.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4740_ecc.c`
- Purpose: JZ4740 Reed-Solomon style ECC provider for the Ingenic abstraction.
- Important symbols: `jz4740_ecc_reset()` enables/reset/selects RS mode; `jz4740_ecc_calculate()` waits for `ENC_FINISH`, reads parity bytes, and rewrites the known empty-page ECC pattern to all `0xff`; `jz4740_ecc_correct()` loads stored ECC bytes, waits for decode completion, and repairs errors via `jz_nand_correct_data()`.
- Dependencies: matched by `ingenic,jz4740-ecc`, using common probe/setup from `ingenic_ecc_probe()`.
- Integration role: supplies the 4-bit/9-byte ECC engine used by the generic Ingenic NAND driver when attached to JZ4740-class hardware.
- Risks: polling timeout is fixed and local; data feeding into the engine is not shown here, so the empty-page ECC special case is important for interoperability with subpage writes. Correction logic only edits indices within `params->size`, silently ignoring out-of-range reports.
- Study notes: unlike the BCH backends, this driver does not use the shared mutex, so serialization expectations rely on external call discipline or the absence of contention.
