# Research: sources/bpf-next/arch/powerpc/platforms/powernv/idle.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/idle.c`
- Purpose: PowerNV cpuidle and CPU-offline implementation for POWER7/8 nap/sleep/winkle and POWER9/10 stop-state idle, including firmware state programming and workarounds.
- Important symbols/config: global state selection (`supported_cpuidle_states`, `pnv_idle_states`, default/deepest stop masks), per-generation entry points (`power7_idle_insn`, `power9_idle_stop`, `power10_idle_stop`, `pnv_cpu_offline`), DT parsing (`pnv_parse_cpuidle_dt()`), and init via `machine_subsys_initcall(powernv, pnv_init_idle_states)`.
- Dependencies/integration: depends on OPAL idle APIs (`opal_config_cpu_idle_state`, `opal_slw_set_reg`, `opal_resync_timebase`), PACA fields, stop-instruction helpers (`isa206_*`, `isa300_*`), runlatch, SMT sibling coordination, and KVM-specific stop workarounds on POWER9.
- Risks/study notes: this is correctness-critical low-level code with explicit handling for lost SPR/TB state, HMI wakeups, DD-level hardware bugs, and concurrency across sibling threads. The device-tree-derived `psscr` validation and the per-generation save/restore paths are the key areas to study first.
