# Research: sources/bpf-next/drivers/mtd/nand/spi/macronix.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/macronix.c`
- Purpose/integration: Macronix (`0xC2`) support with vendor op for reading ECCSR, continuous-read toggling, read-retry support, private state `macronix_priv`, and a broad chip table across multi-die and high-density parts.
- Dependencies/risks/study: relies on vendor-op sanity checking in core, `MACRONIX_FEATURE_ADDR_READ_RETRY`, and config bit `MACRONIX_CFG_CONT_READ`; note `write_cache_variants` mix `true` and `false` in program-load macros, so semantics of “random data load” vs full load are worth checking against macro definitions.
