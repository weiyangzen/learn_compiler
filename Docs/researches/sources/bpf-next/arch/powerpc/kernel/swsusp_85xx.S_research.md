# Research: sources/bpf-next/arch/powerpc/kernel/swsusp_85xx.S

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/swsusp_85xx.S`
- Purpose: BookE/FSL e500-style hibernation suspend/resume assembly.
- Important symbols/config: `swsusp_arch_suspend`, `swsusp_arch_resume`, save-area offsets `SL_*`, SPRG/TCR/TB save-restore.
- Dependencies: `swsusp_save`, `restore_pblist`, `flush_dcache_L1`, `flush_instruction_cache`, `_tlbil_all`, BookE timer/TLB SPRs.
- Integration role: architecture-specific hibernation path for 85xx-class systems with a different MMU/SPR model from classic Book3S.
- Risks: page copyback is simplistic and assumes the runtime environment is stable enough to execute with current mappings until TLB invalidation; restore correctness depends on exact SPR ordering.
- Study notes: compare with `swsusp_32.S`; this variant swaps SDR1/BAT handling for BookE TCR/SPRG/TLB flows.
