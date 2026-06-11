# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_platform_types.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_platform_types.h`
- Purpose: canonical enums for Xe platforms and subplatforms.
- Important symbols: `enum xe_platform`, `enum xe_subplatform`.
- Dependencies/integration: used in device descriptors, platform checks, and feature selection like PAT tables.
- Risks/study notes: ordering is documented as graphics-version/chronological; code relying on equality is fine, but ordering assumptions should be treated carefully.
