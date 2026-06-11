# Research: sources/bpf-next/sound/soc/fsl/imx-hdmi.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-hdmi.c`
- Purpose: HDMI machine driver for i.MX audio links, covering HDMI output or input and optional SII902x left-justified framing.
- Important symbols: `struct cpu_priv`, `struct imx_hdmi_data`, `imx_hdmi_hw_params()`, `imx_hdmi_init()` jack setup, and `imx_hdmi_probe()`.
- Dependencies/integration: uses `sound/hdmi-codec.h`, `fsl_sai.h` sysclk IDs for SAI CPUs, DT booleans `hdmi-out` / `hdmi-in`, and static codec device names `hdmi-audio-codec.1/.2`.
- Risks/study notes: probe rejects both/neither direction flags. `imx_hdmi_hw_params()` hardcodes 2 slots and computes sysclk as `8 * slot_width * rate`; comments call this “256 or 192 * rate”, so studying the exact ratio/path in attached CPU DAIs is important.
