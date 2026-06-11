# Research: sources/bpf-next/include/linux/mtd/nand-gpio.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/nand-gpio.h`
- Purpose: platform data for GPIO-driven NAND controllers.
- Key symbols: `struct gpio_nand_platdata` with partition list, `options`, `chip_delay`, and `adjust_parts()` callback.
- Dependencies/integration: board code can alter partition layout after size detection. Risk/study notes: `adjust_parts()` mutates platform partitioning based on probed size, so consumers need to treat partition arrays as dynamic board policy rather than static description.
