# Research: sources/bpf-next/drivers/clk/socfpga/clk-periph.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-periph.c`
Implements older SoCFPGA peripheral clocks instantiated from DT. Key elements are `clk_periclk_recalc_rate()`, `clk_periclk_get_parent()` reading `CLKMGR_DBCTRL`, and `__socfpga_periph_init()` which sets up optional `div-reg` and `fixed-divider` metadata before registering the clock and provider. Integration is legacy DT-node driven clock creation; study note: the effective rate can include both an auxiliary divider register and the main register’s low 9-bit divider.
