# Research: sources/bpf-next/arch/x86/realmode/rm/realmode.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/realmode.h`
Purpose: minimal shared interface for the realmode blob. Important symbols: assembler macro `LJMPW_RM(to)` for explicit far jumps using `real_mode_seg`, and `REALMODE_END_SIGNATURE`. Integration role: used across assembly files and integrity checks in wakeup code. Risks/study notes: `LJMPW_RM` exists because gas cannot encode the needed relocatable segment form automatically.
