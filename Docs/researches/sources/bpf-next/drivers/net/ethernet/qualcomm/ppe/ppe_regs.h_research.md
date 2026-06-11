# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe_regs.h

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe_regs.h`
Purpose: hardware register and table definition header for PPE. Important content is the exhaustive address/stride/bitfield macro set plus helper `FIELD_MODIFY` wrappers for multiword table layouts. Dependencies are only Linux bitfield helpers, but nearly every PPE source file relies on these macros as the hardware ABI. Study notes: this file is the anchor for understanding the opaque config tables in `ppe_config.c` and the debugfs counter walkers.
