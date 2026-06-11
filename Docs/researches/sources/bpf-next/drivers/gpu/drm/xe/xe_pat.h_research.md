# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pat.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pat.h`
- Purpose: public PAT interface and PAT table entry definition.
- Important symbols: `struct xe_pat_table_entry { value, coh_mode, valid }`, coherency constants `XE_COH_NONE/1WAY/2WAY`, cache query APIs, `XE_PAT_INVALID_IDX`, `XE_L3_POLICY_*`.
- Dependencies/integration: consumed by PAT init/dump logic and by VM/PT code that needs PAT indices and coherency/compression metadata.
- Risks/study notes: `XE_COH_*` values are not raw hardware field values; callers should use accessors instead of decoding `value` ad hoc.
