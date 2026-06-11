# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-s5p.h

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-s5p.h`
- Purpose: prototype header and common limits/constants for the original S5P JPEG backend.
- Important symbols: `S5P_JPEG_MIN/MAX_*`, `S5P_JPEG_RAW_IN_*`, `S5P_JPEG_RAW_OUT_*`, and the `s5p_jpeg_*` backend prototypes.
- Dependencies/integration: included by `jpeg-core.c` and `jpeg-hw-s5p.c`.
- Risks/study notes: width/height limits here are also used by shared format-validation code in `jpeg-core.c`, so changing them would affect all S5P-style queue negotiation.
