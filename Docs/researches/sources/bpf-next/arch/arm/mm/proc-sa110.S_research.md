# Research: sources/bpf-next/arch/arm/mm/proc-sa110.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-sa110.S`
- Purpose: StrongARM-110 backend with clock-switching control and v4 write-back MMU maintenance.
- Key symbols/config: `cpu_sa110_proc_init/fin` toggle clock switching via CP15 c15 ops, `cpu_sa110_do_idle` forces an uncacheable read then WFI-like idle, `cpu_sa110_switch_mm` calls `v4wb_flush_kern_cache_all`.
- Dependencies/integration: Uses StrongARM-specific hardware assumptions from `<mach/hardware.h>` plus standard `legacy_pabort`, `v4wb_tlb_fns`, `v4wb_user_fns`.
- Risks/study notes: Idle and proc-init/fin have platform-specific clock behavior beyond normal MMU/cache duties, so debugging power issues needs this file, not just generic ARM MM code.
