# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/pior507d.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/pior507d.c`
Implements PIOR output control for `NV507D`-class cores. `pior507d_ctrl()` optionally folds hsync/vsync polarity and pixel depth from `nv50_head_atom` into a caller-supplied control word, then emits `PIOR_SET_CONTROL`; `pior507d_get_caps()` hardcodes `dp_interlace = true`. Integration role: output routing for external TMDS/TV encoder paths; risk is mixing `NV507D` and `NV837D` field macros, which assumes compatible bit layouts.
