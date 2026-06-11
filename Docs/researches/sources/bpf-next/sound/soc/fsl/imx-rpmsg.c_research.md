# Research: sources/bpf-next/sound/soc/fsl/imx-rpmsg.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-rpmsg.c`
- Purpose: machine driver for RPMsg-backed audio cards, pairing a CPU DAI with an optional local codec while supporting low-power-audio suspend behavior.
- Important symbols: `struct imx_rpmsg`, `imx_rpmsg_hw_params()`, `imx_rpmsg_late_probe()`, and `imx_rpmsg_probe()`.
- Dependencies/integration: depends on the RPMsg PCM platform name supplied by the CPU node/platform data, optional `audio-codec` phandle, reserved memory setup, and `imx-pcm-rpmsg.h`.
- Risks/study notes: `late_probe()` mutates the codec driver’s `pm` pointer globally after copying it into static `lpa_pm`; that is invasive and potentially affects all users of that codec driver. Probe temporarily overwrites `card.dev->of_node` with the CPU node to reuse common OF parsers.
