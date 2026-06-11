# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_query.h

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_query.h`
- Purpose: declaration header for the i915 query ioctl entrypoint.
- Important symbols: single prototype `i915_query_ioctl(struct drm_device *dev, void *data, struct drm_file *file)`.
- Dependencies/integration: included by ioctl-registration code elsewhere in i915; pairs with `i915_query.c`.
- Risks: none in this file itself; it is just the internal interface declaration.
- Study notes: use as a signpost only; all substantive behavior lives in `i915_query.c`.
