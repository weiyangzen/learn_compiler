# Research: sources/bpf-next/drivers/clk/clk-s2mps11.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-s2mps11.c`
- Purpose: shared Samsung PMIC clock-output driver for S2MPG10/S2MPS11/S2MPS13/S2MPS14/S5M8767 families.
- Key symbols/config: `struct s2mps11_clk`, shared `s2mps11_clks_init` entries for `AP/CP/BT`, DT parsing from a `clocks` child node with `clock-output-names`, and variant-specific register selection in probe.
- Dependencies/integration/risks: uses the parent `sec_pmic_dev` regmap, registers each clock plus a `clkdev` lookup, and adds an OF onecell provider; S2MPS14 skips the CP clock, so consumers must tolerate a sparse set; remove path manually drops the saved OF-node reference and each lookup entry.
