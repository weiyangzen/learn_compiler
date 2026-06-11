# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_rc.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_rc.h`
Purpose: public RC control interface. Important symbols: init, enable, disable. Dependencies/integration: minimal header around `struct xe_guc`; `enum slpc_gucrc_mode` is forward-declared but unused here. Risks/study notes: the header is intentionally narrow; most semantics live in the `.c` implementation comments.
