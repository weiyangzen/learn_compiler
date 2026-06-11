# Research: sources/bpf-next/arch/arm/mach-omap2/cpuidle44xx.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cpuidle44xx.c`
- Purpose: cpuidle implementation for OMAP4/OMAP5 SMP systems, including simple, SMP-voted, and coupled idle entry paths.
- Important symbols: `struct idle_statedata`, `omap4_idle_data[]`, `omap5_idle_data[]`, `omap_enter_idle_{simple,smp,coupled}()`, `abort_barrier`, `cpu_done[]`, `mpu_lock`.
- Dependencies: `omap4_enter_lowpower()`, powerdomain/clockdomain APIs, tick broadcast helpers, CPU and cluster PM notifiers, GIC workaround helpers.
- Integration role: drives coordinated MPUSS low-power entry across both CPUs and aligns cpuidle state definitions with the low-level MPUSS suspend code in `omap-mpuss-lowpower.c`.
- Risks: coupled path spins waiting for CPU1 OFF and relies on `cpu_done[1]` to break failed attempts; several paths are tied to silicon errata and GIC ROM workaround behavior.
- Study notes: OMAP5 uses a smaller state set and `CPUIDLE_FLAG_TIMER_STOP` rather than coupled idle.
