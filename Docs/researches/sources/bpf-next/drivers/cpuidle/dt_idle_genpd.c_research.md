# Research: sources/bpf-next/drivers/cpuidle/dt_idle_genpd.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/dt_idle_genpd.c`
- Purpose: Helpers for constructing CPU generic PM domains and attaching CPUs to them based on DT idle-state descriptions.
- Important symbols/config: `dt_idle_pd_alloc()` allocates a `generic_pm_domain`, parses genpd idle states, and stores driver-specific per-state `u32` data; `dt_idle_pd_init_topology()` and `dt_idle_pd_remove_topology()` build/remove parent-child domain links from DT `power-domains`.
- Dependencies: OF/genpd parsing, runtime PM, CPU device lookup, the caller-supplied `parse_state()` callback for state-specific DT decoding.
- Integration role: used by RISC-V SBI cpuidle code to model hierarchical CPU/domain idle state selection.
- Risks/study notes: each parsed state allocates a separate `u32` blob in `states[i].data`, so free paths matter; `dt_idle_attach_cpu()` marks the attached device IRQ-safe, conditionally runtime-resumes it if the CPU is online, and exposes it as a syscore device.
