# Research: sources/bpf-next/include/linux/integrity.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/integrity.h`
Purpose: core integrity subsystem declarations for key loading and inode-change tracking.  
Important symbols: `enum integrity_status`, `integrity_load_keys()`, `struct integrity_inode_attributes`, and inline store/change-detection helpers.  
Dependencies/integration: tied to CONFIG_INTEGRITY and inode i_version semantics, including stacked-filesystem handling.  
Risks/study notes: change detection intentionally uses device, inode number, and i_version together because i_version alone is insufficient on stacked filesystems.
