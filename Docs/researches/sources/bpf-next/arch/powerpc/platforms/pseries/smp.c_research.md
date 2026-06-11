# Research: sources/bpf-next/arch/powerpc/platforms/pseries/smp.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/smp.c`
- Purpose: pSeries SMP bring-up and IPI logic, including RTAS CPU start, OF spin-loop tracking, per-CPU setup, and optional doorbell-based sibling IPIs.
- Key symbols/config: `smp_startup_cpu()` uses `query-cpu-stopped-state` and `start-cpu`; `smp_pSeries_kick_cpu()` releases secondaries via `paca_ptrs[nr]->cpu_start`; `pSeries_smp_probe()` selects XIVE/XICS hooks and may replace the generic IPI path with `dbell_or_ic_cause_ipi()`.
- Dependencies/integration/risk: depends on RTAS, PACA, XICS/XIVE, VPA init, and CPU feature / KVM guest checks. Study notes: boot-time assumptions differ depending on whether firmware supports query-cpu-stopped-state; doorbells are only used in narrow topologies/guest modes.
