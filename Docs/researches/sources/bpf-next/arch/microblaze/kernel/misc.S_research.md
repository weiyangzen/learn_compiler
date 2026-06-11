# Research: sources/bpf-next/arch/microblaze/kernel/misc.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/misc.S`
Small MMU utility assembly: `_tlbia` flushes all non-reserved TLB entries using `tlb_skip`, `_tlbie` flushes one translation via `rtlbsx/rtlbx`. It integrates with MMU management elsewhere; correctness depends on `tlb_skip` matching reserved boot mappings.
