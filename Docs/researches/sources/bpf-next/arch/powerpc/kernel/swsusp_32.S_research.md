# Research: sources/bpf-next/arch/powerpc/kernel/swsusp_32.S

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/swsusp_32.S`
- Purpose: 32-bit Book3S hibernation suspend/resume assembly path.
- Important symbols/config: `swsusp_arch_suspend`, `swsusp_arch_resume`, `swsusp_save_area`, `turn_on_mmu`, save-area offsets `SL_*`.
- Dependencies: `swsusp_save`, restore page list symbols (`restore_pblist`, `pbe_*`), BAT/TB/MSR/SDR1 SPR access, cache/TLB management instructions.
- Integration role: captures enough CPU state to survive hibernation image creation, then during resume copies image pages back and reconstructs MMU/timebase/register state before returning to C.
- Risks: heavy assumptions about mapping identity, BAT coverage, and old/new kernel equivalence are documented in comments. Large blocks of BAT restore are compiled out with `#if 0`, so behavior depends on remaining MMU assumptions.
- Study notes: the resume path temporarily runs with translation effectively constrained, copies memory page-by-page, then re-enables MMU with restored state via `rfi`.
