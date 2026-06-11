# Research: sources/binutils-gdb/sim/bfin/dv-bfin_eppi.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_eppi.c`
Implements the newer EPPI peripheral mostly as a GUI-backed sink for DMA output rather than a full bidirectional interface. Core behavior is MMR storage plus `bfin_eppi_gui_setup()` and DMA writes routed to `bfin_gui_update()`, while DMA reads are stubbed to `0`. It integrates with `gui.h` for frame output and with the simulator DMA hooks, but RX, timing, interrupts, and most hardware semantics are absent.
