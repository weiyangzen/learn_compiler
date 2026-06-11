# Research: sources/bpf-next/arch/sh/boards/mach-ap325rxa/setup.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/sh/boards/mach-ap325rxa/setup.c`
Comprehensive AP325RXA board file. It registers Ethernet, NOR/NAND flash, LCDC/backlight/panel callbacks, CEU camera capture with reserved DMA memory and GPIO lookup, two SDHI ports, fixed regulators, lots of pinmux/gpio setup, I2C devices, and self-refresh code registration; dependencies span clocks, DMA coherent memory declaration, media/video, MMC, flash, regulators, and memblock reservation. Integration role is full platform bring-up plus reserved-memory setup for CEU; risks are heavy pinmux/register sequencing, mixed old GPIO and gpiod APIs, and manual CEU coherent memory reservation/removal from memblock. Study note: `ap325rxa_mv_mem_reserve()` is critical to understanding CEU buffer placement.
