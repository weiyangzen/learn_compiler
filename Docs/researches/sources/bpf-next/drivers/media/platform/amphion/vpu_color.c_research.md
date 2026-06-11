# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_color.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_color.c`
- Purpose: converts between firmware/internal color enums and V4L2 colorspace/xfer/matrix/quantization values.
- Important symbols/config: lookup tables `colorprimaries`, `colortransfers`, `colormatrixcoefs`; helpers `*_v2i` and `*_i2v`; full-range conversion is booleanized.
- Dependencies/integration: used by decode message unpacking and format reporting/control propagation.
- Risks/study notes: unsupported table entries map to `0`/`LAST`, so unknown firmware values silently degrade; only quantization uses direct boolean conversion rather than table lookup.
