# Research: sources/bpf-next/drivers/interconnect/icc-clk.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/icc-clk.c`
- Purpose: adapter that exposes ordinary clocks as an interconnect provider so ICC votes become clock rate changes.
- Important symbols/configuration: `struct icc_clk_provider` embeds `struct icc_provider` plus per-clock `struct icc_clk_node`; `icc_clk_set()` enables/disables the clock based on `src->peak_bw` and programs rate with `icc_units_to_bps`; `icc_clk_get_bw()` reports current clock rate back as peak bandwidth.
- Dependencies/integration: built on common ICC core primitives (`icc_node_create`, `icc_node_add`, `icc_link_create`, `icc_provider_register`) and common clock framework APIs. Uses `of_icc_xlate_onecell()` and publishes a `struct icc_onecell_data` DT view with master/slave node pairs.
- Risks/study notes: only the master node carries clock-backed data; slave nodes are placeholders for path topology. Error unwinding uses `icc_nodes_remove()` but provider memory is devm-managed, so ownership split is worth tracking.
