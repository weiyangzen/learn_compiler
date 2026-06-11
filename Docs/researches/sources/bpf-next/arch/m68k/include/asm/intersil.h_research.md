# Research: sources/bpf-next/arch/m68k/include/asm/intersil.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/intersil.h`
Purpose: register and bit definitions for the Intersil 7170 RTC used on Sun3 systems. Important symbols are the command bit masks, `struct intersil_dt`, `struct intersil_7170`, `clock_va`, `intersil_clock`, and `intersil_clear()`. Integration role is low-level RTC access via a memory-mapped global base. Risk/study note: struct layout must match hardware byte layout exactly; no barriers or access wrappers beyond volatile casting are provided.
