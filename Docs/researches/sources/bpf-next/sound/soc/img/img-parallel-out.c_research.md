# Research: sources/bpf-next/sound/soc/img/img-parallel-out.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/img/img-parallel-out.c`
- Purpose: simple playback-only driver for IMG parallel audio output, with minimal format/polarity programming and DMAengine integration.
- Important symbols: `struct img_prl_out`; `img_prl_out_hw_params()` accepts only stereo S24_LE/S32_LE and sets `clk_ref` to `rate * 256`; `img_prl_out_set_fmt()` only interprets clock inversion; `img_prl_out_reset()` uses top-level reset and restores the control register with output disabled.
- Dependencies: requires reset `rst`, clocks `sys` and `ref`, runtime PM for `clk_ref`, and generic DMAengine PCM registration.
- Integration role: narrow CPU playback DAI for a non-I2S parallel transport block.
- Risks: supported ASoC format space is intentionally tiny; no explicit clock-provider/format selection exists beyond edge polarity. The reset routine depends on the reset controller existing and behaving synchronously.
- Study notes: compared with IMG I2S/SPDIF drivers, this is the simplest transport block in the subset and a good starting point for the common probe/runtime-PM pattern.
