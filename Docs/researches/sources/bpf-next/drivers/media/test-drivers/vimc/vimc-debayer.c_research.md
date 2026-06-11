# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-debayer.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-debayer.c`
- Purpose: debayer subdevice that accepts Bayer sink formats, exposes RGB888-family source formats, allocates an output frame on stream start, and converts each pixel by averaging a configurable mean window around the source mosaic.
- Risks/study notes: `vimc_debayer_calc_rgb_sink()` is computationally expensive (`window^2` work per output pixel) and includes verbose debug tracing inside the inner loops; only RGB888-class outputs are supported, while sink-code support is driven by the local Bayer order table rather than the broader common pixel map.
