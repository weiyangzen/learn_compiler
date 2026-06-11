# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base907c.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base907c.c`
- Purpose: `907c`-class base window variant adding richer input-LUT and CSC support on top of the shared base-window model.
- Important symbols/configuration: `base907c_image_set()`, `base907c_xlut_set/clr()`, `base907c_ilut()`, `base907c_csc()`, `base907c_csc_set/clr()`, `csc_drm_to_base()`, exported function table `base907c`, and `base907c_new()`.
- Dependencies/integration: Uses NV907C class methods, `head907d_olut_load` callback for ILUT data, DRM CTM (`drm_color_ctm`) conversion, and shared notifier/semaphore/update helpers from `507c`.
- Risks: CSC conversion clamps to hardware limits and drops constant offsets because DRM CTM lacks them; color pipeline behavior depends on precise format/LUT programming and could regress subtly.
- Study notes: The main advancement over older classes is color management. Focus on how DRM color abstractions are translated into NV907C base-window CSC/LUT programming.
