# Research: sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_mode.c

Source group: `group-002135-db80e830fa53`
Grouped report: `Docs/researches/groups/group-002135-db80e830fa53_research.md`

## `sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_mode.c`
- Purpose: data-only mode table for the ET8EK8 sensor, encoding one power-on sequence plus multiple capture modes with timing, frame geometry, bus format, and register writes.
- Key symbols/config: each `static struct et8ek8_reglist` bundles `.type`, an `et8ek8_mode` descriptor, and a sentinel-terminated `.regs` list; `meta_reglist` exposes version `"V14 03-June-2008"` and manifest-order pointers to all modes.
- Dependencies/integration: depends on `et8ek8_reg.h` types/constants and V4L2 media-bus format macros; this file is clearly meant to be consumed by a separate runtime driver via the exported `meta_reglist`.
- Risks: heavy reliance on magic register values and comments rather than named bitfields; mode correctness depends on register ordering (`"Need to set firstly"`); several modes mix raw 10-bit and DPCM8 bus formats, so caller selection must match receiver capabilities exactly.
- Study notes: the timing comments are the real map here, tying register sets to PLL/SPCK/CCP2/HCOUNT/VCOUNT choices; `max_exp` tracks frame height minus margin; `0x125D`/`0x125E`/`0x1263` appear central to output path selection.
