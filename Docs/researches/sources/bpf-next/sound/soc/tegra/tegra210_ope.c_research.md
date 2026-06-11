# Research: sources/bpf-next/sound/soc/tegra/tegra210_ope.c

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_ope.c`
- Purpose: top-level Tegra210 OPE driver that owns the main OPE block plus PEQ and MBDRC subblocks, registering one ASoC component and coordinating child regmaps.
- Important symbols: `tegra210_ope_component_probe()` initializes PEQ and MBDRC and then forces the component regmap to the OPE regmap for DAPM correctness; `tegra210_ope_hw_params()` programs RX/TX CIF and invokes `tegra210_mbdrc_hw_params()`; runtime PM save/restore handles all three regmaps and PEQ RAM snapshots.
- Dependencies/integration: depends on `tegra210_peq_*` and `tegra210_mbdrc_*`; probe expects child DT nodes for PEQ and MBDRC and a main compatible `nvidia,tegra210-ope`.
- Risks: the `Data Flow Direction` control only updates `ope->data_dir` in software and never writes `TEGRA210_OPE_DIR`; DAIs advertise mono and `S8`, but `tegra210_ope_set_audio_cif()` rejects channels `< 2` and rejects S8; runtime PM preserves PEQ RAM explicitly but not MBDRC RAM.
- Study notes: this is the integration point to study first for OPE because it explains why one component owns multiple regmaps and how subblocks are surfaced as extra mixer controls.
