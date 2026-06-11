# Research: sources/bpf-next/arch/sparc/prom/misc_64.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/misc_64.c`
Purpose: miscellaneous sparc64 IEEE-1275 and sun4v/LDOM PROM services. Important symbols: `prom_service_exists`, reboot/halt/power-off helpers, MMU map/unmap/TLB-load helpers, memory retain/unumber queries, sleep interfaces, and SMP CPU start/stop/idle routines. Dependencies/integration: all route through `p1275_cmd_direct`, with optional LDOM hooks and cached MMU/memory instance handles. Risks/study notes: this file is the main high-level firmware RPC surface; several calls return firmware status directly and can alter machine-wide state, so handle caching and service-name correctness matter.
