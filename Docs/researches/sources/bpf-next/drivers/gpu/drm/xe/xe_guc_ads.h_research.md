# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ads.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ads.h`
- Small public header for ADS lifecycle and scheduler reset-policy toggling.
- Exposes the two-phase population model explicitly: minimal pre-hwconfig, full populate, and post-load golden LRC fill.
- Study note: this API is intentionally narrow; almost all interesting state lives in `xe_guc_ads_types.h` and the implementation file.
