# Research: sources/bpf-next/arch/x86/realmode/rm/realmode.lds.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/realmode.lds.S`
Purpose: linker script defining exact section layout of the realmode ELF image. Important symbols: `real_mode_seg`, `pa_real_mode_base`, `pa_text_start`, `pa_ro_end`, `video_cards`, inclusion of generated `pasyms.h`. Dependencies: `PAGE_SIZE`, generated `pasyms.h`, section names emitted by assembly/C objects. Integration role: turns symbols into absolute/relative `pa_*` values later consumed by runtime relocation and by the reloc tool. Risks/study notes: section boundaries drive runtime permission split (`ro_end`, text start) and relocation typing; discards debug/note sections to keep payload minimal.
