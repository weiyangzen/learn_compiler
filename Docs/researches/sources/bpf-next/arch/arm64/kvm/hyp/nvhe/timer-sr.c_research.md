# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/timer-sr.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/timer-sr.c`
- Purpose: EL2 timer trap programming for non-VHE/hVHE guests and a helper for host `CNTVOFF_EL2`.
- Important symbols/config: `__kvm_timer_set_cntvoff()`, `__timer_disable_traps()`, `__timer_enable_traps()`; trap bit handling depends on `has_hvhe()`, protected mode, host timer offset configuration, and `has_broken_cntvoff()`.
- Dependencies/integration: invoked from host hypercalls and guest switch paths.
- Risks/study notes: CNTHCTL bit placement differs under hVHE (`<< 10`); protected mode intentionally leaves physical counter accessible because it does not offset it.
