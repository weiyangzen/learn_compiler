# Research: sources/bpf-next/include/linux/intel_tpmi.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/intel_tpmi.h`
Purpose: external interface for Intel TPMI core discovery/control helpers.  
Important symbols: version parsing macros, supported TPMI IDs, and accessors for platform data, auxiliary resources, feature status, and debugfs directory.  
Dependencies/integration: auxbus clients use this to discover TPMI resources and access control/status metadata.  
Risks/study notes: feature status returns read/write blocking information, implying policy enforcement outside the client; IDs are sparse and some are special meta IDs.
