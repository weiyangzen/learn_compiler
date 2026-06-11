# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_heci_gsc.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_heci_gsc.h`
- Purpose: public definitions for GSC/CSC HECI IRQ bit helpers and device state.
- Important symbols/configuration: `GSC_IRQ_INTF(x)` and `CSC_IRQ_INTF(x)` encode interrupt bits; `struct xe_heci_gsc` holds `mei_aux_device *adev` and synthetic IRQ number.
- Dependencies/integration: used by GT interrupt handling and device init code.
- Study notes: macros document the unusual bit numbering for GSC vs CSC interfaces.
