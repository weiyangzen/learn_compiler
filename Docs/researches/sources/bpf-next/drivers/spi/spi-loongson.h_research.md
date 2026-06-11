# Research: sources/bpf-next/drivers/spi/spi-loongson.h

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-loongson.h`
Shared ABI/header for the Loongson SPI drivers: register offsets, bit definitions, persistent controller state in `struct loongson_spi`, and the exported init/PM declarations. Study this file first when tracing the core because cached register fields (`spcr`, `sper`, `spsr`, `para`, `sfcs`, `timi`) explain what suspend/resume and reconfiguration preserve.
