# Research: sources/bpf-next/drivers/mtd/nand/spi/foresee.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/foresee.c`
- Purpose/integration: FORESEE (`0xCD`) support with one shared free-layout and two ECC status decoders: generic-strength-based for `F35SQA*` and finer-grained range decoding for `F35SQB002G`.
- Dependencies/risks/study: uses `STATUS_ECC_MASK` directly for one family and a custom mask for another; note `F35SQA` reports full configured strength when any correctable bitflips occur, which biases upper layers toward conservative relocation.
