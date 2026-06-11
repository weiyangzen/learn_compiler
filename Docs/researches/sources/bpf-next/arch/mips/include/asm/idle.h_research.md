# Research: sources/bpf-next/arch/mips/include/asm/idle.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/idle.h`
- Purpose: idle/wait-state interface and cpuidle state descriptor.
- Important symbols/config: `cpu_wait` function pointer, `r4k_wait`, `using_skipover_handler()`, `check_wait()`, `mips_cpuidle_wait_enter()`, and `MIPS_CPUIDLE_WAIT_STATE`.
- Dependencies/integration/risk: depends on cpuidle core. Integration is platform CPU idle selection; behavior hinges on `cpu_wait` initialization.
