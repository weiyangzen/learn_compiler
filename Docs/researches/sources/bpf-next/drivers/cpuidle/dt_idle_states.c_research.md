# Research: sources/bpf-next/drivers/cpuidle/dt_idle_states.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/dt_idle_states.c`
- Purpose: Parses DT CPU idle-state nodes into `struct cpuidle_driver` state entries.
- Important symbols/config: `init_state_node()` fills `enter`, `enter_s2idle`, residency/latency fields, flags, and names from DT; `idle_state_valid()` enforces that each idle-state phandle at a given index is identical across all CPUs in the driver mask.
- Dependencies: OF CPU/state-node helpers, `of_match_node()` against driver-supplied compatible table, cpuidle state layout.
- Integration role: common parser used by platform cpuidle drivers such as the RISC-V SBI driver to avoid repeating DT binding handling.
- Risks/study notes: missing/invalid DT properties fail state parsing; only non-coupled DT states get `enter_s2idle = enter` here; uniformity checking means heterogeneous per-CPU state lists are treated as firmware misconfiguration.
