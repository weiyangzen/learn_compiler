# Research: sources/bpf-next/sound/soc/meson/g12a-toacodec.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/g12a-toacodec.c`
Purpose: Glue codec driver that routes one of several TDM/I2S inputs to the internal analog DAC path on G12A/SM1. Important symbols: `g12a_toacodec_mux_put_enum()` synchronizes DAT/LRCLK/BCLK selection fields and also updates `CTRL0_MCLK_SEL`; DAI macros define three playback inputs and one capture output; `g12a_toacodec_input_hw_params()` clamps downstream output to `TOACODEC_OUT_CHMAX` (2 channels). Dependencies: shared `meson-codec-glue` input/output ops, `AXG_TDM_FORMATS`, `regmap_field`, reset/ioremap helpers, and DT bindings for DAI IDs. Integration role: exposes codec-to-codec links where upstream TDM interfaces feed the internal DAC, with SoC match data changing bitfield positions and lane-select controls. Risks/study notes: the `FIXME` notes MCLK selection is inferred from mux choice rather than discovered from the actual TDM clock source, so non-A/B/C clock topologies would be fragile.
