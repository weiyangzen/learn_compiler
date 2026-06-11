# Research: sources/bpf-next/arch/arm/kernel/cpuidle.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/cpuidle.c`
Purpose: ARM cpuidle method dispatch and per-CPU ops initialization from DT. Important symbols/config: linker table `__cpuidle_method_of_table`, per-CPU `cpuidle_ops`, `arm_cpuidle_simple_enter()`, `arm_cpuidle_suspend()`, `arm_cpuidle_get_ops()`, `arm_cpuidle_read_ops()`, and `arm_cpuidle_init()`. Dependencies/integration: reads `enable-method` from CPU DT nodes and copies `__initconst` ops into persistent storage. Risks/study: failure modes are explicit (`-ENOENT`, `-EOPNOTSUPP`, etc.); suspend path assumes registered ops provide both `init` and `suspend`.
