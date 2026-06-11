# Research: sources/bpf-next/arch/loongarch/power/hibernate_asm.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/power/hibernate_asm.S`
- Purpose: assembly half of software suspend/hibernate: save callee-visible state on suspend and restore memory/GPRs on resume.
- Important symbols: `swsusp_asm_suspend` stores selected registers into `saved_regs` then branches to `swsusp_save`; `swsusp_asm_resume` walks `restore_pblist`, copies page backup entries back, restores registers, and returns 0.
- Dependencies/integration: depends on layout constants like `PT_R*` and `PBE_*`, and on global `saved_regs`.
- Risks/study notes: only a subset of registers is saved here, relying on surrounding C code and hibernation flow to handle the rest; page-restore loop is low-level and performance-critical.
