# Research: sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4780_bch.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4780_bch.c`
- Purpose: JZ4780 BCH ECC provider implementing the shared Ingenic ECC API.
- Important symbols: `jz4780_bch_reset()` programs block/parity sizes and strength; `jz4780_bch_write_data()` / `...read_parity()` optimize mixed 32-bit and byte accesses; `jz4780_correct()` decodes error count and flips 16-bit masks into the data buffer.
- Dependencies: DT match `ingenic,jz4780-bch`; custom probe wraps `ingenic_ecc_probe()` and forces clock rate to `200 MHz`.
- Integration role: hardware ECC backend for the generic Ingenic NAND controller on JZ4780 systems.
- Risks: `clk_set_rate()` return value is ignored; correction semantics depend on hardware reporting error masks over 16-bit words (`buf[(index * 2) + 0/1]`), so buffer layout assumptions are strict. Timeout path only reports generic `-ETIMEDOUT`.
- Study notes: compared with JZ4725B, this hardware exposes parity size directly instead of separate encode/decode counts.
