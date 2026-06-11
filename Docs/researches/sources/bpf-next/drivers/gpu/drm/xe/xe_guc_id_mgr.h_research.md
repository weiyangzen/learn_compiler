# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_id_mgr.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_id_mgr.h`
Purpose: public API for GuC context-ID allocation. Important symbols: init, locked reserve/release, unlocked PF range reserve/release, and printer support. Dependencies/integration: forward declarations only. Risks/study notes: header parameter names say `count` while implementation init argument is `limit`; the semantic contract comes from the `.c` doc comment.
