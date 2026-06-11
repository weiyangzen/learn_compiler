# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_bridge_cs35l56.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_bridge_cs35l56.c`
- Purpose: Sidecar bridge helper for systems that pair a CS42L43 codec with left/right CS35L56 smart amps over an ASP link.
- Key symbols: `asoc_sdw_bridge_cs35l56_asp_init()` adds bridge speaker widgets/routes, limits volume per amp prefix, and programs codec/CPU TDM slots and sysclks; `bridge_dai_template` defines the fixed codec-to-codec link; `*_count_sidecar()`/`*_add_sidecar()`/`*_spk_init()` integrate with a generic machine-card builder.
- Dependencies/integration: keyed off `ctx->mc_quirk & SOC_SDW_SIDECAR_AMPS`; uses `name_prefix` configuration for `"AMPL"` and `"AMPR"` and external helper `asoc_sdw_cs35l56_volume_limit()`.
- Risks/study notes: slot and clocking assumptions are hardcoded to 48 kHz, 4x16-bit slots, and specific component names (`"cs42l43-codec"`, `"spi-cs35l56-left/right"`), so portability is low.
