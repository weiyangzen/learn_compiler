# Research: sources/bpf-next/sound/soc/fsl/imx-es8328.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-es8328.c`
- Purpose: board-style machine driver for an i.MX + ES8328 design, including AUDMUX routing and optional headset jack GPIO detection.
- Important symbols: `struct imx_es8328_data`, `imx_es8328_dai_init()`, static jack GPIO/pin arrays, DAPM widgets/controls, and `imx_es8328_probe()`.
- Dependencies/integration: requires DT `mux-int-port`, `mux-ext-port`, `ssi-controller`, and `audio-codec`; programs AUDMUX via `imx_audmux_v2_configure_port()` and registers a single-link ASoC card.
- Risks/study notes: port numbering is converted from 1-based DT to 0-based AUDMUX API. The driver uses a global `headset_jack`, so multiple instances would share jack state.
