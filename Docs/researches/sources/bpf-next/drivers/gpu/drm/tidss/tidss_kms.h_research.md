# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_kms.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_kms.h`
- Purpose: KMS init declaration.
- Important symbols/config: `tidss_modeset_init()`.
- Dependencies/integration: called from `tidss_drv.c` after DISPC/OLDI init.
- Risks/study notes: intentionally tiny header; most behavior is internal to `tidss_kms.c`.
