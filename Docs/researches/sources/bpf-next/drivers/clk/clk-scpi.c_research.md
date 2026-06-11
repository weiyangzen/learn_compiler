# Research: sources/bpf-next/drivers/clk/clk-scpi.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-scpi.c`
- Purpose: SCPI clock driver for both variable-rate clocks and DVFS clocks, with optional registration of a virtual `scpi-cpufreq` device.
- Key symbols/config: `struct scpi_clk`, two ops tables (`scpi_clk_ops` and `scpi_dvfs_ops`), per-child node matching on `"arm,scpi-dvfs-clocks"` vs `"arm,scpi-variable-clocks"`, and ID lookup through `clock-indices`.
- Dependencies/integration/risks: depends on `get_scpi_ops()`, registers clocks from each child node under `"arm,scpi-clocks"`, and publishes a custom phandle resolver that matches SCPI IDs rather than child order; `scpi_clocks_remove()` calls `of_clk_del_provider(np)` inside a child loop, which looks like cleanup against the parent node instead of each child provider.
