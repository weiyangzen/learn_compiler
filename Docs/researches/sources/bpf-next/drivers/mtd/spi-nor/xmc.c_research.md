# Research: sources/bpf-next/drivers/mtd/spi-nor/xmc.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/xmc.c`
- Purpose: minimal XMC manufacturer table with no custom behavior beyond part identification and capability flags.
- Important symbols: `xmc_nor_parts[]` lists `XM25QH64A` and `XM25QH128A`; `spi_nor_xmc` exposes the manufacturer descriptor.
- Dependencies: only the generic SPI-NOR part/flag definitions from `linux/mtd/spi-nor.h` and `core.h`.
- Integration role: lets the common SPI-NOR probe path match these JEDEC IDs and apply generic 4K erase/dual/quad-read behavior.
- Risks: no fixups are present, so correctness depends entirely on the generic core and the static part descriptors being sufficient.
- Study notes: useful as a baseline example of a “table-only” manufacturer backend.
