# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_modes.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_modes.c`
- Purpose: tiny EDID/DDC helper for connector probing.
- Key symbols/config: `psb_intel_ddc_get_modes()` wraps `drm_get_edid()`, updates the connector EDID property, and adds modes.
- Dependencies/integration/risks: called by LVDS and likely other output code; straightforward glue with no local policy beyond “EDID if present.”
