# Research: sources/bpf-next/drivers/clk/uniphier/Makefile

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/Makefile`
Purpose: build manifest for the UniPhier clock driver objects. It always includes the shared core plus separate implementations for cpugear, fixed-factor, fixed-rate, gate, mux, and the SoC data tables for `sys`, `mio`, and `peri`. Integration role: there is no conditional object granularity inside the directory; Kconfig selects the whole set. Study note: the split cleanly separates generic registration logic from large static data arrays.
