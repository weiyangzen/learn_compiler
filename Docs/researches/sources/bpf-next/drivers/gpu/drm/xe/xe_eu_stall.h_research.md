# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_eu_stall.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_eu_stall.h`
Purpose: public EU-stall support checks and function declarations. Important symbols: stream open/init helpers, sampling-rate/buffer-size queries, `xe_eu_stall_supported_on_platform()` which excludes SR-IOV VFs and allows PVC or graphics version `>= 20`. Dependencies/integration: depends on GT types and SR-IOV helpers. Risks/study notes: support policy is intentionally simple and platform-gated at compile-visible boundaries.
