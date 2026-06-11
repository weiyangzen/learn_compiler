# Research: sources/bpf-next/include/linux/int_log.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/int_log.h`
Purpose: fixed-point integer log helper declarations.  
Important symbols: `intlog2()` and `intlog10()`, both returning values scaled by `2^24`.  
Dependencies/integration: math utility interface for callers that want deterministic fixed-point logs without floating point.  
Risks/study notes: input must be nonzero; scaling convention is unusual and documented in comments, so misuse is likely if callers assume plain integer logs.
