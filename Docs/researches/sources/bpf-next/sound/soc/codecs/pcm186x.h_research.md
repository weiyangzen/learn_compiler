# Research: sources/bpf-next/sound/soc/codecs/pcm186x.h

Source group: `group-004301-01e9aa7af716`
Grouped report: `Docs/researches/groups/group-004301-01e9aa7af716_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm186x.h`
- Shared ABI/header for the PCM186x family: declares chip variants, supported PCM rates/formats, paged register map layout, bit masks, and the exported core entry points.
- Important symbols: `enum pcm186x_type`, `PCM186X_RATES`, `PCM186X_FORMATS`, the large register namespace (`PCM186X_*`), and exported declarations `pcm186x_regmap` / `pcm186x_probe()`.
- Study notes: this header is the hardware contract for both the SPI wrapper and the core driver. Register numbering uses virtual page offsets (`PCM186X_PAGE_BASE(n)`), which explains the regmap range configuration in the core.
