# Research: sources/bpf-next/arch/m68k/sun3/intersil.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/sun3/intersil.c`
Purpose: RTC read/write implementation for Sun-3 using the Intersil clock chip. `sun3_hwclk()` stops the clock, copies between `struct rtc_time` and `struct intersil_dt`, then restarts it with IRQ-safe sequencing. Risk/study note: observe the year offset (`+68`) and that `tm_sec` is first loaded from `csec` then overwritten by `second`, which may merit a closer correctness check.
