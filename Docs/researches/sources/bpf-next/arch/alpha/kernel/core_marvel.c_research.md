# Research: sources/bpf-next/arch/alpha/kernel/core_marvel.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/core_marvel.c`
- Purpose: brings up Marvel/IO7 systems: discovers IO7s, creates hoses, sets DMA windows, provides PCI config ops, PAL-mediated RTC access, custom I/O mapping, and AGP support.
- Dependencies/integration/risk/study notes: tightly linked to GCT parsing, IO7 CSR maps, PAL `cserve`, `alpha_agp_info`, scatter-gather arenas, and VGA hose logic. Study notes: this is the richest multi-hose implementation here, and the main risks are CSR magic values, vmalloc-backed remaps of SG PTEs, and several visible FIXMEs around console encoding and abort handling.
