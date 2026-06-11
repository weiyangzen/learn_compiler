# Research: sources/bpf-next/include/linux/iio/afe/rescale.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/afe/rescale.h`
- Purpose: helper types and APIs for IIO “rescale” frontend devices that adapt another channel’s units/scale/offset.
- Important symbols: `struct rescale_cfg`, `struct rescale`, `rescale_process_scale()`, `rescale_process_offset()`.
- Dependencies/integration: depends on IIO channel/provider APIs. `struct rescale` stores both source channel and synthesized `iio_chan_spec`.
- Risks: this layer can expose wrong engineering units if numerator/denominator/offset are miscomputed or mismatched to `scale_type`.
- Study notes: useful when tracing how “virtual” IIO channels are derived from a raw source.
