# Research: sources/bpf-next/drivers/clk/ux500/u8500_of_clk.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/u8500_of_clk.c`
Main DT-based clock topology builder for U8500. It allocates/reset-controller state, discovers PRCC base addresses from `of_address_to_resource()`, registers a large PRCMU clock tree, fixed clocks (`rtc32k`, `smp_twd`), then enumerates PRCC P-clocks and K-clocks into sparse two-cell lookup tables. Child DT nodes named `"prcmu-clock"`, `"clkout-clock"`, `"prcc-periph-clock"`, `"prcc-kernel-clock"`, `"rtc32k-clock"`, `"smp-twd-clock"`, and `"prcc-reset-controller"` each get a provider or reset-controller hookup. Risks/study notes: this file is table-heavy and integration-critical; most individual registrations are not checked for `IS_ERR()`, `rstc` is heap-allocated and effectively leaked for lifetime use, and provider naming/order must match DT consumers exactly.
