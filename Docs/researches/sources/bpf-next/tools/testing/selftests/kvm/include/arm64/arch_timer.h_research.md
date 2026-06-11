# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/arch_timer.h

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/arch_timer.h`
Purpose: guest-side helpers for ARM generic timers plus host helpers for querying the timer IRQ wired to a vCPU. Important symbols: `enum arch_timer`, conversion macros, `timer_get_cntct()`, `timer_set/get_cval()`, `timer_set/get_tval()`, `timer_set/get_ctl()`, and `vcpu_get_vtimer_irq()` / `vcpu_get_ptimer_irq()`. Dependencies/integration: depends on architectural sysregs and KVM vCPU timer control attrs. Risks/study notes: all accessors branch on `VIRTUAL` vs `PHYSICAL` and fail hard for unknown timer types; count reads use `isb()` where timing visibility matters.
