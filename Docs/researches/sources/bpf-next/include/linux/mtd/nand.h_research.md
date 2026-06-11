# Research: sources/bpf-next/include/linux/mtd/nand.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/nand.h`
- Purpose: generic modern NAND device abstraction above raw/SPI-specific implementations.
- Key symbols: memory organization (`struct nand_memory_organization`), positions/iterators, ECC engine abstractions and helpers, `struct nand_device`, BBT APIs, register/unregister wrappers, many geometry conversion inlines.
- Dependencies/integration: this is the mid-layer between `mtd_info` and specialized NAND backends; it centralizes ECC selection, bad-block accounting, and request iteration. Risk/study notes: many helpers derive geometry from `memorg`, so device init must populate it correctly before `nanddev_init()`; page/block iterator helpers are important for understanding how upper MTD requests get split.
