# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sor907d.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sor907d.c`
Newer SOR backend for `NV907D`. Control emission is simpler: caller passes a prebuilt `ctrl`, and `get_caps()` reads actual capability bits from `disp->sync` notifier memory using `NVBO_RV32`. Integration role is a more data-driven output capability path; risk is dependence on notifier layout and `or * 2` indexing being correct for the generation.
