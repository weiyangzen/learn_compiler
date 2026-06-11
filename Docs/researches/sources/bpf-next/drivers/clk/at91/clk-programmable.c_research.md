# Research: sources/bpf-next/drivers/clk/at91/clk-programmable.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-programmable.c`
Purpose: Implements programmable clock outputs (`PCKx`) with SoC-specific parent selection encoding and prescaler behavior. Important symbols are `struct clk_programmable`, `clk_programmable_determine_rate()`, `clk_programmable_set_parent()`, `clk_programmable_set_rate()`, and the exported layout constants for RM9200, SAM9G45, and SAM9X5. Dependencies are `regmap`, common clock mux/rate APIs, optional `mux_table`, and PCKR register definitions. Integration role is to back the `prog0/prog1/...` clocks which then feed `pck0/pck1/...` system clocks. Risks/study notes: rate search only considers achievable outputs at or below the request, and this driver performs direct register writes without a shared lock even though PCK registers are also power/ready-sensitive.
