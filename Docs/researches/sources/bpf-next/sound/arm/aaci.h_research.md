# Research: sources/bpf-next/sound/arm/aaci.h

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/arm/aaci.h`
- Purpose: PL041 AACI register definitions and runtime structure declarations.
- Important symbols/config: defines register offsets, CR/SR/ISR/IE/MainCR bitfields, slot flags, reset/sync bits, and runtime structs `aaci_runtime` and `aaci`.
- Dependencies/integration: used only by `aaci.c` in this manifest; `aaci_runtime` stores PIO ring-pointer state, per-stream AC97 PCM assignment, FIFO sizing, and spinlock-protected control state.
- Risks/study notes: there are duplicated symbolic groups for interrupt bits (`ISR_*`/`IE_*`) with similar names but different contexts, which makes misusing the wrong macro family easy when reading or modifying code.
