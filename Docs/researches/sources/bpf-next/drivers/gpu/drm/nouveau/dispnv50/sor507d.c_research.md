# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sor507d.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sor507d.c`
Same pattern as `pior507d.c`, but for SOR outputs. `sor507d_ctrl()` programs `SOR_SET_CONTROL`, and `sor507d_get_caps()` hardcodes DP interlace capability. Integration role is encoder-output control for older SOR hardware; risk is again cross-class field packing (`NV507D` + `NV837D`) and capability overstatement if not all outputs truly interlace.
