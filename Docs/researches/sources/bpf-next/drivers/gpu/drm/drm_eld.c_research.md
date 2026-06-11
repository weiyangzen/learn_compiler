# Research: sources/bpf-next/drivers/gpu/drm/drm_eld.c

Source group: `group-001630-66ad2e432f96`
Grouped report: `Docs/researches/groups/group-001630-66ad2e432f96_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_eld.c`
- Purpose: tiny helper layer for reading/writing Short Audio Descriptors inside an ELD buffer.
- Important symbols/configuration: `drm_eld_sad_get()` extracts one SAD from an ELD buffer into `struct cea_sad`; `drm_eld_sad_set()` performs the inverse. Both use `drm_eld_sad_count()`, `DRM_ELD_CEA_SAD()`, `drm_eld_mnl()`, and the EDID-side pack/unpack helpers `drm_edid_cta_sad_set()` / `drm_edid_cta_sad_get()`.
- Dependencies: ELD layout macros from `drm_eld.h` and SAD encoding helpers from `drm_edid.h`.
- Integration role: complements `drm_edid_to_eld()` in `drm_edid.c`; these helpers are for later consumers that need structured access to already-built ELD data.
- Risks: bounds checking is only against the SAD count encoded in the ELD; correctness depends on the ELD buffer already being well-formed and on `mnl`/offset macros being consistent with the buffer contents.
- Study notes: this file is intentionally minimal and mostly exposes stable utility wrappers rather than new parsing logic.
