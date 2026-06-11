# Research: sources/bpf-next/arch/powerpc/kernel/swsusp_asm64.S

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/swsusp_asm64.S`
- Purpose: 64-bit hibernation suspend/resume assembly for both Book3S_64 and non-Book3S PPC64 variants.
- Important symbols/config: `swsusp_arch_suspend`, `swsusp_arch_resume`, `swsusp_save_area`, `SAVE_*`/`RESTORE_*` macros, offsets `SL_*`. Feature-gated handling for `CONFIG_PPC_BOOK3S_64`, firmware LPAR, and non-Book3S TCR/SPRG1.
- Dependencies: `swsusp_save`, `restore_pblist`, `do_after_copyback`, `slb_flush_and_restore_bolted`, cache flush/TLB ops, feature fixup macros.
- Integration role: preserves CPU execution state, restores memory image page-by-page, reconstitutes TB/MSR/SLB/TCR state, then returns into resumed kernel execution.
- Risks: assembly has to preserve enough state while executing partially on the old/restored image; PPC64 Book3S path mixes cache flush, TLB invalidation, and later SLB restoration, so ordering bugs would be catastrophic.
- Study notes: the split between assembly restore and C `do_after_copyback()` is deliberate. The same source supports multiple PPC64 MMU/firmware environments through feature sections.
