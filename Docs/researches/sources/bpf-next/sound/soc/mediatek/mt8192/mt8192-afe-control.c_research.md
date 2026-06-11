# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-control.c

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-control.c`
- Implements shared helper logic rather than user-facing controls: rate-to-register encoding and generic per-DAI private-data allocation.
- Important symbols: `mt8192_general_rate_transform()`, `dai_memif_rate_transform()`, `pcm_rate_transform()`, and dispatcher `mt8192_rate_transform()`; `mt8192_dai_set_priv()` allocates/copies DAI-private structs into `afe_priv->dai_priv[id]`.
- Dependencies: device logging, devm allocation, and `mt8192_afe_private`.
- Integration role: all MEMIF/DAI hw_params paths use these rate encoders; I2S and other DAI registration code use `mt8192_dai_set_priv()` for per-endpoint state.
- Risks: unsupported rates silently fall back to default register values after a warning, which is safer than failing but can mask configuration bugs.
- Study note: only `MEMIF_DAI`, `MEMIF_MOD_DAI`, and `DAI_PCM_*` have special rate domains; everything else uses the general table.
