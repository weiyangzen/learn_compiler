# Research: sources/bpf-next/include/linux/resctrl_types.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/resctrl_types.h`
Purpose: shared event/type definitions for resctrl monitoring and MBA configuration, factored out from architecture-specific internals. Important symbols are transaction bit definitions (`READS_TO_LOCAL_MEM`, etc.), `MAX_EVT_CONFIG_BITS`, `enum resctrl_event_id`, `QOS_NUM_L3_MBM_EVENTS`, and `MBM_STATE_IDX()`. Integration role is to standardize monitor event IDs and event-configuration bit meanings across resctrl core and arch backends. Risk: event IDs are used as array indices and some values intentionally match hardware encodings, so renumbering is ABI-sensitive inside the kernel.
