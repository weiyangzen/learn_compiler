# Research: sources/bpf-next/arch/sh/include/asm/spi.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/spi.h`
- Purpose/key symbols: Platform-info struct for SH SPI controllers: bus number, chip-select count, and board-provided `chip_select()` callback.
- Dependencies/integration/risks: Integration is via platform data into SPI master driver code. Risk is callback correctness around CS polarity/state sequencing.
