# Research: sources/bpf-next/arch/mips/txx9/rbtx4927/prom.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/rbtx4927/prom.c`
- Purpose/integration: board PROM hook for memory registration and early serial output.
- Key symbols/deps: `rbtx4927_prom_init()` adds RAM via `memblock_add(0, tx4927_get_mem_size())` and initializes early putchar on SIO0.
- Study notes: this is extremely early init; it depends on memory sizing from generic TX4927 SDRAM decode.
