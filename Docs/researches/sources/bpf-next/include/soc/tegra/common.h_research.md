# Research: sources/bpf-next/include/soc/tegra/common.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/common.h`
This is a small common Tegra helper header focused on OPP-table initialization. The main public surface is `struct tegra_core_opp_params`, `soc_is_tegra()`, `devm_tegra_core_dev_init_opp_table()`, and the convenience wrapper `devm_tegra_core_dev_init_opp_table_common()` that forces `init_state = true` and treats `-ENODEV` as non-fatal. It depends only on generic device/types/errno support and integrates as a lightweight SoC capability shim for drivers that may run on Tegra or elsewhere. Risk is low; the main behavioral detail to remember is the deliberate suppression of `-ENODEV`, which makes the common helper safe for optional Tegra support.
