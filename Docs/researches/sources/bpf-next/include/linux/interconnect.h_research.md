# Research: sources/bpf-next/include/linux/interconnect.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/interconnect.h`
Purpose: consumer-side interconnect bandwidth API.  
Important symbols: bandwidth-unit conversion macros, `ICC_ALLOC_DYN_ID`, `struct icc_bulk_data`, path acquisition APIs, enable/disable, bandwidth/tag setters, name access, and bulk helpers with stubbed-out disabled-config behavior.  
Dependencies/integration: used by device drivers to request bus/interconnect performance constraints, usually from DT-described paths.  
Risks/study notes: unit macros are easy to misuse because some are bytes/sec and some bits/sec conversions; in no-INTERCONNECT builds most APIs silently no-op or return NULL, so consumers must degrade gracefully.
