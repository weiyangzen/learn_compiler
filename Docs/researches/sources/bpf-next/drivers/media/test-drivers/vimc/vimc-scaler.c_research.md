# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-scaler.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-scaler.c`
- Purpose: non-Bayer scaler/crop subdevice with active-state format and crop negotiation, source-frame allocation on stream enable, and nearest-neighbor resampling from sink crop rectangle to source dimensions.
- Risks/study notes: source format largely follows sink format, so this block scales/crops more than it converts; `vimc_scaler_fill_src_frame()` is simple nearest-neighbor copying with no filtering; crop/format changes are blocked while streaming, and only non-Bayer mbus codes are accepted.
