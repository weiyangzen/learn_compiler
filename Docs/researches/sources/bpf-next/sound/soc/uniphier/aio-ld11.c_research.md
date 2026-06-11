# Research: sources/bpf-next/sound/soc/uniphier/aio-ld11.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/uniphier/aio-ld11.c`
- Purpose: static LD11/LD20 SoC description for UniPhier AIO. It maps logical streams to hardware blocks, publishes DAI capabilities, PLL enable defaults, and OF match data.
- Important symbols: `uniphier_aio_ld11[]` encodes SW mapping (`rb`, `ch`, `iif/oif`, `iport/oport`, `och`) per endpoint; `uniphier_aio_dai_ld11[]` defines playback/capture formats/rates/channels and binds SoC-specific DAI ops; `uniphier_aio_ld11_spec` vs `uniphier_aio_ld20_spec` differ mainly in `addr_ext`.
- Dependencies/integration: consumes names/IDs/structs from `aio.h` and external ops like `uniphier_aio_i2s_ld11_ops`, `uniphier_aio_spdif_ld11_ops*`; `uniphier_aio_probe/remove` come from the common UniPhier core.
- Risks: shared routing numbers are board-critical static data; compress and non-compress SPDIF outputs share the same `rb/ch/oif/oport`, so higher-level code must serialize or otherwise manage contention.
- Study notes: this file is data-driven, so understanding the driver means correlating `.swm` selectors with virtual register maps described in `aio.h`/`aio-reg.h`.
