# Research: sources/bpf-next/sound/soc/renesas/rcar/ctu.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/ctu.c`
- Purpose: Channel Count/Conversion Unit control; exposes mixer-style controls for pass-through or matrix coefficients and attaches CTU blocks into CMD-routed pipelines.
- Important symbols/config: `struct rsnd_ctu` stores pass map, four coefficient rows (`sv[4]`), and reset control; `rsnd_ctu_value_init()` programs `CTU_CPMDR`, `CTU_SCMDR`, `CTU_SVxxR`; `rsnd_ctu_id()`/`id_sub()` collapse raw IDs into shared hardware block + subchannel numbering; PCM-new registers `CTU Pass`, `CTU SV0..SV3`, `CTU Reset`.
- Dependencies/integration/risks: probe attaches CTU to CMD via `rsnd_cmd_attach()`, uses core kcontrol infrastructure, and relies on SCU regmap from `gen.c`. Risks: matrix programming is entirely user-driven, reset only clears software shadow state, and comments warn CTU should not be combined with TDM split semantics.
