# Research: sources/bpf-next/include/dt-bindings/clock/tegra186-clock.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra186-clock.h`
Purpose: DT binding ABI for Tegra186 clock IDs, with a long Doxygen taxonomy grouping external inputs/outputs, display, audio, storage, PLL, NAFLL, MPHY, PCIe, USB, and system clocks. Important symbols are the `TEGRA186_CLK_*` numeric IDs and `TEGRA186_CLK_CLK_MAX 624`; comments also encode semantics such as mux/gate/divider origin and special behavior for `EMC`, `PLLE_PWRSEQ`, `KFUSE`, `GPU`, and PLL branches. Dependency/integration role: consumers are Tegra clock drivers and DT nodes that must agree on these exact IDs when requesting/resetting clocks. Risks/study notes: this is ABI-like data, so renumbering is dangerous; there are aliases/deprecations (`PLL_P`, `DBGAPB`, `GPC2CLK`), sparse numbering, and a few comment/name mismatches worth noting during audits, e.g. `TEGRA186_CLK_I2S6` comment references `I2C6`, and the I2C group docs mention duplicate `I2C1` plus undocumented `I2C10/7` later in the file.
