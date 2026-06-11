# Research: sources/bpf-next/drivers/cpuidle/cpuidle-ux500.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-ux500.c`
- Purpose: Minimal dual-state cpuidle driver for Ux500/DB8500 that upgrades from WFI to PRCMU-managed retention when all online CPUs rendezvous.
- Important symbols/config: `master` atomic counts CPUs entering idle; `master_lock` serializes “master CPU” selection; `ux500_idle_driver` exposes WFI plus `"ApIdle"` with timer-stop semantics.
- Dependencies: PRCMU APIs (`prcmu_gic_decouple()`, `prcmu_copy_gic_settings()`, `prcmu_set_power_state()`), SMP helpers, generic cpuidle registration.
- Integration role: probe only enables PRCMU wakeup sources and registers the static driver; deeper-state entry itself performs the coordination and hardware programming.
- Risks/study notes: retention entry is safe only after GIC decouple, remote CPU WFI confirmation, and no pending IRQs in GIC/PRCMU; the path relies on manual recoupling on some failures and always decrements `master`, so reasoning about lock/error paths matters.
