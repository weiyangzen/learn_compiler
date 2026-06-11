# Research: sources/bpf-next/drivers/perf/arm_spe_pmu.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_spe_pmu.c`
- Purpose: perf AUX-trace driver for ARM Statistical Profiling Extension. It validates SPE feature use, programs profiling/filter sysregs, manages per-CPU PPI delivery, and handles circular/snapshot AUX buffers.
- Important symbols/config: `struct arm_spe_pmu` tracks supported CPUs, SPE version, feature bits, alignment/max-record constraints, and per-CPU `perf_output_handle`; format ABI spans `config`..`config4` for timestamps, PA/PCT, jitter, branch/load/store/SIMD/FP filters, event filters, inverse filters, latency, and discard mode; `arm_spe_perf_aux_output_begin/end()` and `arm_spe_pmu_next_off()` are the core buffer-management path.
- Dependencies/integration: depends on ARM64 sysregs (`PMSCR_EL1`, `PMSFCR_EL1`, `PMBLIMITR_EL1`, etc.), perf AUX buffer APIs, percpu IRQ affinity, CPU hotplug state, and feature discovery from `ID_AA64DFR0_EL1`, `PMBIDR_EL1`, `PMSIDR_EL1`.
- Risks/study notes: buffer management is the hardest part here, especially alignment padding, snapshot half-buffer policy, and truncation/collision reporting; event init rejects `freq` mode and some filters unless hardware advertises them; probe hard-fails when KPTI leaves the profiling buffer inaccessible at EL0.
