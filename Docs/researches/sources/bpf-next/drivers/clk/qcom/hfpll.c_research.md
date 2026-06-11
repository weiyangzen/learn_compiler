# Research: sources/bpf-next/drivers/clk/qcom/hfpll.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/hfpll.c`
- Purpose: generic HFPLL platform driver registering one regmap-backed PLL clock per compatible and exporting it via OF clock provider.
- Important symbols: `struct hfpll_data` instances (`qcs404`, `msm8976_a53`, `msm8976_a72`, `msm8976_cci`) capture register offsets, default values, VCO constraints, and lock bit; `qcom_hfpll_probe()` builds a `clk_hfpll` object dynamically.
- Dependencies: uses `clk-hfpll.h` for hardware ops/data layout, `devm_regmap_init_mmio()`, `devm_clk_register_regmap()`, and OF match data to select PLL characteristics.
- Integration role: each DT node supplies `clock-output-names`; the driver maps a small MMIO block, binds the compatible-specific `hfpll_data`, registers the clock, and adds a single-hw provider to the device tree.
- Risks: this driver assumes one parent at index 0 and no explicit parent-name lookup beyond that; the “firmware remains responsible” comment explains why `CLK_IGNORE_UNUSED` is used, so Linux will not gate a clock that may already be critical for CPU operation.
- Study notes: unlike the SoC-specific CC drivers, this file is a reusable primitive clock driver, not a controller with indexed clock tables or reset maps.
