# Research: sources/binutils-gdb/sim/bfin/dv-bfin_spi.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_spi.c`
Stub SPI controller with a small amount of status behavior layered over a register block. The notable logic is that writes to `TDBR` can set `RXS/TXS` when `SPE` is enabled in `TDBR_CORE` mode, and reads from `RDBR` can clear flags in `RDBR_CORE`; otherwise most registers are simple storage. Integration is limited to MMR/DMA presence and a `stat` port, with no external device, serial shift, or FIFO modeling.
