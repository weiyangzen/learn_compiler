# Research: sources/bpf-next/arch/arm/include/asm/cpuidle.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/cpuidle.h`
Purpose: common ARM CPU-idle declarations/macros. Important symbols are `arm_cpuidle_simple_enter`, `ARM_CPUIDLE_WFI_STATE{,_PWR}`, `struct cpuidle_ops`, `struct of_cpuidle_method`, `CPUIDLE_METHOD_OF_DECLARE`, and init/suspend helpers. Depends on proc idle functions and `CONFIG_CPU_IDLE`; it integrates DT-described idle methods with cpuidle drivers. Risks/study: when CPU idle is disabled, APIs quietly stub out, and the WFI state macros hardcode minimal latency/residency defaults.
