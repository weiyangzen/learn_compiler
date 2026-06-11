# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_catalog.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_catalog.c`
This is the static hardware-description table source: feature bit masks, supported format arrays, SSPP/MIXER/DSPP/PINGPONG/DSC/CDM/VBIF/PERF sub-block definitions, QoS LUTs, and per-generation catalog includes. Integration role is foundational: higher layers consult these constant tables to decide capabilities, register block layouts, IRQ presence, and format support; risk is configuration drift because many generation-specific masks and tables are hardcoded here and must match silicon/register programming precisely.
