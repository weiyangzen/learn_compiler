# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly.c`
Top-level overlay plane constructor across GPU generations. `nv50_ovly_new()` picks an overlay DMA class (`ovly507e/827e/907e/917e`), creates the plane, then immediately attaches the overlay-immediate companion via `nv50_oimm_init()`. Dependencies are `nvif_mclass()` and per-generation constructors; risk is two-step creation where a successful plane allocation followed by immediate-channel failure leaves cleanup burden to callers.
