# Research: sources/bpf-next/sound/soc/meson/aiu-acodec-ctrl.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu-acodec-ctrl.c`
- Purpose: AIU internal DAC control component that muxes I2S/PCM input into the internal analog codec path.
- Important symbols: DAPM mux `ACODEC SRC`, output switch `ACODEC OUT EN`, three DAIs (`CTRL_I2S`, `CTRL_PCM`, `CTRL_OUT`), and `aiu_acodec_ctrl_input_hw_params()` which clamps output exposure to 2 channels.
- Dependencies/integration: Uses `meson-codec-glue` helpers for input/output glue behavior and DAI probe/remove logic; registered by `aiu.c` only on platforms with `has_acodec`.
- Risks/study notes: The custom enum put handler force-disconnects the mux before reprogramming clocks/data source, which is safer for DAPM state but easy to miss when tracing routing behavior. Probe sets a mandatory DIN skew workaround because otherwise output saturates.
