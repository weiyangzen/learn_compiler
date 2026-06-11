# Research: sources/bpf-next/arch/microblaze/include/asm/pvr.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/pvr.h`
Purpose: Processor Version Register definitions and decoding macros. It defines the 12-word `struct pvr_s`, many `PVR*` bit masks, convenience macros for cache/MMU/FPU/family properties, and `cpu_has_pvr()`/`get_pvr()`. Study note: this is the canonical source for mapping hardware synthesis options into runtime capability flags.
