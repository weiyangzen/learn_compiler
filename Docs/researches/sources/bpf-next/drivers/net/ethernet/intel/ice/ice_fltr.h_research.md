# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fltr.h

Source group: `group-002499-38d8552a3183`
Grouped report: `Docs/researches/groups/group-002499-38d8552a3183_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fltr.h`
- Purpose: public declarations for the filter helper layer.
- Important symbols/config: exports promiscuous-mode helpers, MAC/VLAN/ethertype add/remove helpers, list-freeing, full-filter removal, and `ice_fltr_update_flags` declaration.
- Dependencies: includes `ice_vlan.h`; exposed types pull in VSI/HW/filter enums from the broader driver.
- Integration role: caller-facing wrapper API for common filter operations on a VSI.
- Risks: `ice_fltr_update_flags` is declared here but not shown in the provided source subset, so this header’s full implementation surface is split across other files.
- Study notes: use this header with `ice_fltr.c` as a convenience facade; the actual switching/filter programming lives below it in unshown hardware-facing routines.
