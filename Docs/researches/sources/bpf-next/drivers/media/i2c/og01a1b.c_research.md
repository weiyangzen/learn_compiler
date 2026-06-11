# Research: sources/bpf-next/drivers/media/i2c/og01a1b.c

Source group: `group-002141-8807e11a4c10`
Grouped report: `Docs/researches/groups/group-002141-8807e11a4c10_research.md`

## `sources/bpf-next/drivers/media/i2c/og01a1b.c`
- Purpose: modern OmniVision OG01A1B sensor driver for a CSI-2 monochrome sensor mode, supporting 1280x1024 output, Y10/Y8 bus formats, runtime PM, and CCI/regmap access.
- Important symbols: `struct og01a1b` stores runtime resources, current mode, selected output code, and control objects; `supported_modes[]` currently has one 1280x1024 mode; `link_freq_configs[]` and the large register tables drive PLL/data-rate and mode setup; `og01a1b_enable_streams()` is the stream-on path.
- Configuration/dependencies: requires a 19.2 MHz input clock, exactly 2 CSI-2 lanes, and a supported link frequency (`500 MHz`) from firmware graph data. Uses optional `avdd`/`dovdd`/`dvdd` regulators, optional reset GPIO, V4L2 CCI helpers, and runtime PM.
- Integration role: single sensor subdev using modern pad stream helpers (`enable_streams`/`disable_streams`), read-only `LINK_FREQ`/`HBLANK`, dynamic `VBLANK`→`EXPOSURE` range coupling, and output-format selection via register `0x3662`.
- Risks: hardware configuration is intentionally strict; unsupported clocking or link-frequency advertisement rejects probe. The driver only exposes one resolution/mode, so any future extension must audit control-range logic and register-table assumptions.
- Study notes: this is a compact example of a current Linux camera driver style: firmware graph validation up front, runtime-PM-powered streaming, large vendor register lists, and V4L2 controls tied directly to sensor timing registers.
