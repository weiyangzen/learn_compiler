# Research: sources/bpf-next/drivers/mtd/nand/spi/xtx.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/xtx.c`
- Purpose/integration: XTX (`0x0B`) support with two ECC/OOB families (`XT26G0xA` and `XT26xxxD`) and a straightforward chip table covering A/D/Q variants.
- Dependencies/risks/study: ECC decoding uses different bit placements between families and `FIELD_GET()` against `STATUS_ECC_MASK` for D-series; layout assumptions are simple half-OOB or fixed-offset schemes.
