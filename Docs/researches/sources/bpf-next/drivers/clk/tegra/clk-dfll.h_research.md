# Research: sources/bpf-next/drivers/clk/tegra/clk-dfll.h

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-dfll.h`
Declares the public DFLL integration API and the SoC-specific descriptor `struct tegra_dfll_soc_data`. The header captures the contract between common DFLL code and Tegra SoC glue: OPP-bearing device, CVB characterization table, rail alignment, and optional trimmer callbacks, plus exported lifecycle hooks (`tegra_dfll_register()`, suspend/resume, runtime PM helpers). Study note: this file is the narrow ABI boundary for per-SoC DFLL drivers.
