# Research: sources/bpf-next/sound/soc/fsl/imx-sgtl5000.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-sgtl5000.c`
- Purpose: board-style machine driver for i.MX + SGTL5000, including AUDMUX routing and codec MCLK setup.
- Important symbols: `struct imx_sgtl5000_data`, `imx_sgtl5000_dai_init()`, widget list, and `imx_sgtl5000_probe()/remove()`.
- Dependencies/integration: requires DT `mux-int-port`, `mux-ext-port`, `ssi-controller`, `audio-codec`; uses `imx_audmux_v2_configure_port()` and codec clock from the SGTL5000 device.
- Risks/study notes: clock ownership is manual (`clk_get`/`clk_put`) rather than devm-managed. Probe defers if SSI or codec device is not ready and performs AUDMUX routing before those lookups complete.
