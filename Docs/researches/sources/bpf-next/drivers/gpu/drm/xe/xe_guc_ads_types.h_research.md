# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ads_types.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ads_types.h`
- Defines `struct xe_guc_ads`, the minimal persistent bookkeeping for the ADS BO and computed section sizes.
- Fields to watch are `bo`, `golden_lrc_size`, `regset_size`, `ads_waklv_size`, and `capture_size`; these are recalculated as initialization advances.
- Integration role is lightweight state shared between `xe_guc.c` and `xe_guc_ads.c`; the real firmware-visible ADS layout is the private packed blob in the `.c` file.
