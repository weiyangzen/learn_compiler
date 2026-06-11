# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_device.h

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_device.h`
- Purpose: narrow header exporting the Poulsbo clock-function table symbol.
- Key symbols/config: `extern const struct gma_clock_funcs psb_clock_funcs;`
- Dependencies/integration/risks: used by the generic display code/chip ops assembly; no extra behavior.
