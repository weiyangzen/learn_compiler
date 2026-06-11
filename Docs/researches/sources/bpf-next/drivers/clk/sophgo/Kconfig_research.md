# Research: sources/bpf-next/drivers/clk/sophgo/Kconfig

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/Kconfig`
Purpose: Kconfig surface for Sophgo clock-controller drivers.

Important symbols/configuration: feature switches for `CLK_SOPHGO_CV1800`, `CLK_SOPHGO_SG2042_PLL`, `CLK_SOPHGO_SG2042_CLKGEN`, `CLK_SOPHGO_SG2042_RPGATE`, `CLK_SOPHGO_SG2044`, and `CLK_SOPHGO_SG2044_PLL`; dependency chain makes SG2042 clockgen depend on PLL and rpgate depend on clockgen; SG2044 PLL selects `MFD_SYSCON` and `REGMAP_MMIO`.

Dependencies/integration: controls which objects in the local `Makefile` build and documents expected oscillator/parent prerequisites.

Risks: text descriptions reveal tight inter-driver ordering assumptions; misconfigured kernels can build only partial Sophgo clock support.

Study notes: useful for understanding product split: CV18xx monolithic controller, SG2042 split PLL/clkgen/rpgate, SG2044 split PLL/common clock.
