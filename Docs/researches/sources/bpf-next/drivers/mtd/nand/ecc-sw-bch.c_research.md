# Research: sources/bpf-next/drivers/mtd/nand/ecc-sw-bch.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/ecc-sw-bch.c`
- Purpose: software BCH ECC engine built on the generic BCH library.
- Important symbols/config: `nand_ecc_sw_bch_calculate()` computes parity and XORs an `eccmask` so erased pages form valid codewords. `nand_ecc_sw_bch_correct()` runs `bch_decode()` and flips data bits in-place. `nand_ecc_sw_bch_init_ctx()` derives or maximizes `step_size`, `strength`, and `code_size`, allocates scratch buffers, and validates the OOB layout’s ECC-byte capacity.
- Dependencies/integration: selected through the generic ECC engine layer in `ecc.c`; depends on `lib/bch.c`, request tweaking helpers, and MTD OOB layout operations.
- Risks: only large-page chips (`oobsize >= 64`) are accepted. Strength maximization depends entirely on available OOB bytes after reserving 2 BBM bytes, so board-supplied layouts matter. Uncorrectable chunks are logged with `pr_err`, which can be noisy on degraded media.
- Study notes: the init path is where most policy lives; the read/write hooks are straightforward chunked calculate/extract/correct loops.
