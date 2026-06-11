# Research: sources/bpf-next/drivers/mtd/nand/spi/gigadevice.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/gigadevice.c`
- Purpose/integration: large GigaDevice (`0xC8`) catalog covering many generations, multiple read-variant sets, fine-grained ECC decoders, optional continuous read support (`gd5fxgm9_set_continuous_read()`), and manufacturer private state `struct gigadevice_priv`.
- Dependencies/risks/study: tightly coupled to core continuous-read logic and extra status register reads (`0xf0`, opcode `0x7c`); study chip-table flags like plane-select and continuous-read hooks. Risk is high behavioral diversity hidden behind one vendor file, including private-state lifecycle and accumulated-vs-last-page ECC semantics.
