# Research: sources/bpf-next/drivers/cpuidle/cpuidle-riscv-sbi.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-riscv-sbi.c`
- Purpose: RISC-V SBI cpuidle platform driver that builds per-CPU cpuidle drivers from DT idle-state nodes, optionally layering generic PM domains on top of CPUs when SBI OSI-style hierarchical topology is available.
- Important symbols/config: `struct sbi_cpuidle_data` stores per-CPU suspend parameters and attached PM-domain device; `struct sbi_domain_state` carries a per-CPU domain-selected suspend state; `sbi_cpuidle_use_osi` gates hierarchical topology; `sbi_cpuidle_use_cpuhp` enables CPU hotplug runtime-PM handling; `sbi_cpuidle_state_match` ties DT `"riscv,idle-state"` to `sbi_cpuidle_enter_state`.
- Dependencies: SBI HSM support (`riscv_sbi_hsm_is_supported()`, `riscv_sbi_hart_suspend()`), DT helpers (`dt_init_idle_driver()`, `of_get_cpu_state_node()`), optional genpd helpers from `dt_idle_genpd.*`, runtime PM/genpd, CPU PM wrappers, per-CPU cpuidle core registration.
- Integration role: `sbi_cpuidle_probe()` detects whether all CPU DT nodes expose `power-domains`/`power-domain-names`, builds PM domains from `/cpus/power-domains`, initializes one cpuidle driver per present CPU, and rewires the deepest state to domain-aware entry when OSI topology is active.
- Risks/study notes: deepest-state replacement assumes domain states are always deeper than CPU-local ones; failure unwinding unregisters using `while (--cpu >= 0)` after `for_each_present_cpu()`, which is slightly awkward around sparse CPU numbering; domain state is per-CPU scratch state and must be cleared on resume/hotunplug to avoid stale suspend parameters.
