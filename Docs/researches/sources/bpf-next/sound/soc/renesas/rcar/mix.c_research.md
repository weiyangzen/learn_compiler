# Research: sources/bpf-next/sound/soc/renesas/rcar/mix.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/mix.c`
- Purpose: SCU mixer block managing up to four SRC-fed inputs into one output with per-input attenuation and optional ramping.
- Important symbols/config: `struct rsnd_mix` tracks one scalar control per physical input lane (`volumeA..D`) plus global ramp controls; `rsnd_mix_pcm_new()` maps SRC IDs to mixer slots (`MDBAR/B/C/D`) and sets one-time shared controls; `rsnd_mix_volume_init/update()` program `MIX_ADINR`, `MIX_MIXMR`, `MIX_MVPDR`, `MIX_MDB*`.
- Dependencies/integration/risks: attaches through CMD, depends on source-ID conventions from hardware topology, and uses shared `volume_ramp_rate[]` from `core.c`. Risk: source-to-volume-slot mapping is hardcoded and partial; an unexpected SRC ID is fatal, so topology assumptions matter.
