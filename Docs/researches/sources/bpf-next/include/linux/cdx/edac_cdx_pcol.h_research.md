# Research: sources/bpf-next/include/linux/cdx/edac_cdx_pcol.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/cdx/edac_cdx_pcol.h`
Purpose: small protocol-definition header for a CDX EDAC MCDI command that reports DDR controller configuration. Important symbols are `MC_CMD_EDAC_GET_DDR_CONFIG` and its offset/length constants. Dependency is `linux/cdx/mcdi.h`; integration role is protocol constant sharing between EDAC code and MCDI request construction. Risk/study note: this is ABI-oriented and entirely offset/size driven.
