# Research: sources/bpf-next/arch/mips/power/cpu.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/power/cpu.c`
Purpose: save/restore processor state for suspend/hibernate and define no-save PFN range. Key symbols: `saved_status`, global `saved_regs`, `save_processor_state()`, `restore_processor_state()`, and `pfn_is_nosave()`. Dependencies: MIPS CP0, FPU, DSP save/restore helpers, and linker symbols `__nosave_begin/__nosave_end`. Integration role: architecture callbacks used by generic suspend code and assembly resume path. Risks/study notes: only status/FPU/DSP are explicitly handled here; general registers are saved elsewhere (`hibernate_asm.S`).
