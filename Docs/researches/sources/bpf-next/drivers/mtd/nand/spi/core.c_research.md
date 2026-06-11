# Research: sources/bpf-next/drivers/mtd/nand/spi/core.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/core.c`
- Purpose/integration: main SPI-NAND framework: op template filling, register access, config-cache/target selection, on-die ECC engine plumbing, page/block I/O, direct-map creation, continuous-read/read-retry handling, manufacturer detection/match, probe/remove, and MTD hook registration.
- Dependencies/risks/study: depends heavily on `spi-mem`, generic NAND/MTD APIs, and manufacturer tables from sibling files; key study points are `spinand_match_and_init()`, `spinand_init()`, `spinand_mtd_read()/write()`, and dirmap/ECC interaction. Risks include retry/continuous-read state complexity, per-target cfg cache correctness, and graceful fallback between SSDR and ODTR paths.
