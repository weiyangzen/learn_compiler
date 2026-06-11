# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/ilt.h

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/ilt.h`
Purpose: declarations for ILT tables and access helpers.  
Important symbols/configuration: exported array sizes and externs for all precomputed tables, plus prototypes for 16-bit/32-bit ILT writes and reads.  
Dependencies/integration: consumed by PHY initialization/calibration code; size macros provide bounds for table-loading loops elsewhere.  
Risks/study notes: this is a thin declaration layer, but array sizes matter because consumers likely assume exact firmware/hardware table lengths.
