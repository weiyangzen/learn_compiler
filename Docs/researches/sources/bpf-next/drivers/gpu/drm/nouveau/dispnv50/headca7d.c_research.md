# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headca7d.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headca7d.c`
Implements `nv50_head_func` for the `NVCA7D` display-head generation: mode timing, viewport, OLUT, cursor, dither, procamp, output-resource, and display-id programming are all emitted through pushbuf methods. Important symbols are `headca7d_*()` helpers and the `headca7d` vtable, which reuses older helpers like `headc57d_olut`, `head907d_ilut_check`, `head917d_curs_layout`, `headc37d_curs_format`, and `headc37d_static_wndw_map`. Integration role: this is the per-head backend used by atomic head state to translate `nv50_head_atom` into `NVCA7D` method packets; risks are tight coupling to hardware enums and silent ABI mismatches if reused helpers no longer match `CA7D` semantics, plus depth `0` being mapped to 24bpp by convention rather than explicit validation.
