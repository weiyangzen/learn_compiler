# Research: sources/bpf-next/include/linux/intel_tcc.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/intel_tcc.h`
Purpose: public API for Intel TCC thermal-control helpers.  
Important symbols: getters/setters for TjMax, offset, current temperature, and offset mask.  
Dependencies/integration: small abstraction over CPU thermal control logic.  
Risks/study notes: API is CPU-index based and exposes mutable offset setting, so callers must understand privilege/policy constraints from implementation.
