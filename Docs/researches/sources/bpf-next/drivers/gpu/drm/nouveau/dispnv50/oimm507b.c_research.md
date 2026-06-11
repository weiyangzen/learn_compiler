# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm507b.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm507b.c`
Implements legacy overlay-immediate channel setup. `oimm507b_init_()` creates an `nvif_object` display channel bound to `wndw->id`, maps it, and assigns a `nv50_wimm_func` (`curs507a`) into `wndw->immd`; `oimm507b_init()` is the class-specific wrapper. Integration role: gives overlay planes a minimal immediate-update path; risks are lack of error handling around `nvif_object_map()` and strong reuse of cursor-style immediate ops for overlays.
