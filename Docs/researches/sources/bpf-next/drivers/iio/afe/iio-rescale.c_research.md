# Research: sources/bpf-next/drivers/iio/afe/iio-rescale.c

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/afe/iio-rescale.c`
- Purpose: generic IIO wrapper that rescales another IIO channel to model voltage dividers, shunts, current-sense amplifiers, RTDs, and temperature transducers.
- Important symbols/config: `rescale_process_scale()` and `rescale_process_offset()` are exported helpers; `struct rescale_cfg` plus `rescale_match[]` select property parsers by compatible string. `rescale_probe()` dynamically mirrors ext_info from the source channel.
- Dependencies: platform device + OF compatible, consumer-side IIO channel API, `linux/iio/afe/rescale.h`, integer math helpers (`gcd`, overflow checks).
- Integration role: behaves like a synthetic one-channel IIO device layered on a source channel, adjusting scale/offset/raw semantics without touching the provider driver.
- Risks: behavior depends on source-channel capabilities; processed-only sources disable `read_avail` semantics and force a 1:1 base scale before rescaling; arithmetic carefully avoids overflow but returns mixed IIO value encodings depending on source scale type.
- Study notes: this is a reusable transformation layer, not hardware access code. The compatible-specific property parsers are the main extension points.
