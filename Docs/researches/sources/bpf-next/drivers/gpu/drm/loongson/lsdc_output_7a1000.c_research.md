# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output_7a1000.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output_7a1000.c`
Purpose: output implementation for LS7A1000, modeling each pipe as a DVO-driven DPI/TMDS-style encoder+connector with optional DDC-based mode detection. Important symbols are the connector mode/detect helpers, the two encoder reset callbacks that program DVO config registers, and `ls7a1000_output_init()`. Study notes: the code assumes transparent external encoders and has no explicit non-transparent bridge model, so it is a simplified output stack centered on DVO plus EDID probing.
