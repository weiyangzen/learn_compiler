# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output.h`
Purpose: shared declarations for per-chip output initialization. It exposes `ls7a1000_output_init()` and `ls7a2000_output_init()` as the chip-specific hooks that populate encoder/connector objects for each display pipe. Integration role: the KMS function tables point here during generic modeset bring-up.
