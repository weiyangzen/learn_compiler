# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_oldi.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_oldi.h`
- Purpose: OLDI-specific constants and API.
- Important symbols/config: input/output port indices, control-register offsets (`OLDI_PD_CTRL`), power-bit macros, and `enum tidss_oldi_link_type`.
- Dependencies/integration: shared between `tidss_oldi.c` and low-level DISPC OLDI code.
- Risks/study notes: link-type enum drives many control-flow decisions in `tidss_oldi.c`; unsupported/secondary modes are intentionally part of the state model.
