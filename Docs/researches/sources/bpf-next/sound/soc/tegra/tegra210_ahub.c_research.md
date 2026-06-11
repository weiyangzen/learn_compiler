# Research: sources/bpf-next/sound/soc/tegra/tegra210_ahub.c

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_ahub.c`
- Purpose: Top-level AHUB/XBAR routing driver. It defines the crossbar-facing DAIs, DAPM widgets/routes, and mux controls that connect ADMAIF/I2S/DMIC/AMX/ADX/MIXER/ASRC/OPE/etc. across multiple Tegra generations.
- Important symbols/config: `tegra_ahub_get_value_enum()` and `tegra_ahub_put_value_enum()` translate human-readable mux selections into bit positions spread across multiple XBAR register parts; large `*_ahub_dais`, `*_ahub_mux_texts`, `*_ahub_mux_values`, widget arrays, and route macros describe the topology; SoC-specific `*_wr_reg()` functions restrict valid XBAR registers for regmap.
- Dependencies/integration: This file is the integration hub for the other Tegra audio blocks. It registers an ASoC component with many DAIs, gates the AHUB clock in runtime PM, and calls `of_platform_populate()` so child platform devices for the actual I/O blocks can bind underneath the AHUB DT node.
- Risks: The topology is almost entirely macro-generated, so name/value mismatches are easy to introduce and hard to review. `tegra234_ahub_component` reuses the Tegra186 route table, so route correctness depends on widget naming compatibility rather than a dedicated t234 route set. Probe order and child-node population matter because the route graph spans many independently bound subdrivers.
- Study notes: `put_value_enum()` is worth tracing in detail: it computes the destination register part, zeroes all other parts, and invokes DAPM power updates per changed register, which is the core of how routing changes propagate into power state.
