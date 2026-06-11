# Research: sources/bpf-next/sound/soc/tegra/tegra210_mbdrc.h

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_mbdrc.h`
- Purpose: register map, bitfield definitions, RAM control constants, band/config structs, and public APIs for the Tegra210 MBDRC block.
- Important symbols: `struct tegra210_mbdrc_band_params` is order-sensitive because it mirrors hardware RAM/register layout; `struct tegra210_mbdrc_config` collects top-level mode plus three band configurations; `TEGRA210_MBDRC_MAX_BIQUAD_STAGES`, `TEGRA210_MBDRC_THRESHOLD_NUM`, and `TEGRA210_MBDRC_RATIO_NUM` size the ABI-visible parameter arrays.
- Dependencies/integration: included by OPE and MBDRC sources; exports `tegra210_mbdrc_regmap_init()`, `tegra210_mbdrc_component_init()`, and `tegra210_mbdrc_hw_params()` for OPE-managed lifecycle.
- Risks: many masks are full-width `0xffffffff << 0`, so callers must already provide width-correct values; the comment explicitly warns that struct element order/size must not change because userspace controls and RAM programming depend on it.
- Study notes: band enum order matches hardware register ordering, so any code iterating bands assumes low/mid/high == register stride order.
