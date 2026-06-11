# Research: sources/bpf-next/drivers/clk/clk-scmi.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-scmi.c`
- Purpose: SCMI protocol clock driver that maps firmware-described clocks into common-clock providers with optional state, rate, parent, and OEM duty-cycle support.
- Key symbols/config: `struct scmi_clk`, feature bitmap `SCMI_CLK_*`, dynamic per-feature `clk_ops` synthesis in `scmi_clk_ops_alloc()` / `scmi_clk_ops_select()`, parent mapping through `clk_parent_data`, and rate-range setup from `scmi_clock_info`.
- Dependencies/integration/risks: consumes the SCMI clock protocol, checks whether the transport supports atomic operations, allocates per-probe ops combinations, and exports a onecell provider; parent `hw` pointers are populated from other SCMI clock IDs in the same array, so registration order and firmware parent numbering matter; duty-cycle support is detected by probing an OEM config key during registration.
