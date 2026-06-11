# Research: sources/bpf-next/sound/soc/fsl/fsl_rpmsg.c

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_rpmsg.c`
- Purpose: lightweight CPU DAI wrapper for rpmsg-based remote audio backends, mainly exposing rates/formats, optional large DMA buffers, and per-stream `mclk`/PLL parent handling.
- Important symbols/config: `fsl_rpmsg_hw_params()` walks the `mclk` parent chain to find `pll8k`/`pll11k` and switches parent based on whether the rate is an 8 kHz multiple; probe clones the template DAI, applies SoC-specific capabilities, optionally special-cases `"rpmsg-micfil-channel"`, and enables low-power-audio buffer sizing through `fsl,enable-lpa`.
- Dependencies/integration: uses runtime PM for `ipg`/`dma` clocks, optional `mclk` and PLL parents, and registers only the DAI/component side. DT properties provide compatible-specific limits and the rpmsg channel name that becomes the CPU DAI name.
- Risks/study notes: large-buffer mode reserves very large static DMA buffers; the file-level `FSL_RPMSG_RATES`/`FSL_RPMSG_FORMATS` macros are effectively stale relative to per-SoC capability tables; this driver does not itself manage rpmsg messaging, so it is mostly the ASoC-facing clock/capability shim.
