# Research: sources/binutils-gdb/sim/bfin/dv-bfin_uart2.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_uart2.c`
New-style UART variant that reuses the old UART helper/backend logic but maps it onto a different MMR layout with `ier_set`, `ier_clear`, dedicated `thr`, and dedicated `rbr`. Integration is intentionally shared with `dv-bfin_uart.h`: DMA read/write and host I/O behavior are the same, and the internal struct layout is kept compatible. Risks are therefore the same fidelity gaps as the old UART, plus some variant-specific simplifications such as reduced MSR/LSR semantics and no FIFO modeling.
