# Research: sources/bpf-next/arch/arm/mm/fsr-2level.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/fsr-2level.c`
Purpose: fault-status decode tables for classic 2-level ARM MMU abort syndromes. Important symbols/config: static arrays `fsr_info[]` and `ifsr_info[]`, mapping syndrome indices to handler function, signal/code, and human-readable name; notable entries route translation and permission faults to `do_translation_fault()`, `do_page_fault()`, or `do_sect_fault()`. Integration/risk/study notes: included directly by `fault.c`; this is data, not logic, so study it as the authoritative mapping from ARMv3-v7 short-descriptor abort codes to Linux fault paths.
