# Research: sources/binutils-gdb/sim/bfin/dv-bfin_ppi.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_ppi.c`
Old-style PPI model, similar to EPPI, focused on GUI-backed transmit/display output rather than a full data-capture engine. The important paths are `bfin_ppi_gui_setup()` to dimension the display from `count/frame/control` and DMA writes forwarded to `bfin_gui_update()`, while DMA reads are stubbed. It integrates with the GUI subsystem and DMA infrastructure; risks are limited hardware fidelity, especially for RX, timing, FIFO, and interrupt behavior.
