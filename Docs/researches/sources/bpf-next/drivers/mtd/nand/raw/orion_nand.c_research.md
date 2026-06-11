# Research: sources/bpf-next/drivers/mtd/nand/raw/orion_nand.c

Source group: `group-002343-d97f6f6def63`
Grouped report: `Docs/researches/groups/group-002343-d97f6f6def63_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/orion_nand.c`
- Purpose: small Marvell Orion glue driver that adapts platform/DT wiring into the raw NAND core, mainly command/address strobes and fast buffer reads.
- Important symbols: `struct orion_nand_info` wraps `nand_controller`, `nand_chip`, and optional clock; `orion_nand_cmd_ctrl()` maps `CLE/ALE` onto address offsets; `orion_nand_read_buf()` has an ARM-specific 64-bit load fast path; `orion_nand_attach_chip()` defaults soft ECC to Hamming.
- Dependencies/integration: consumes `struct orion_nand_data` from DT or platform data (`cle`, `ale`, `bank-width`, `chip-delay`, partitions), uses `nand_scan(nc, 1)`, and registers one MTD named `"orion_nand"`.
- Risks/study notes: non-DT path assumes valid platform data and dereferences `board` without a null guard; bus widths above 16 only trigger `WARN()` and are not sanitized; this is legacy `chip->legacy.*` plumbing with only a thin controller layer.
