# Research: sources/bpf-next/drivers/perf/arm_cspmu/Kconfig

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_cspmu/Kconfig`
- Purpose: build-time configuration for the generic Arm CoreSight architecture PMU driver and vendor extension backends.
- Important symbols/configuration: `ARM_CORESIGHT_PMU_ARCH_SYSTEM_PMU` is the base tristate; `NVIDIA_CORESIGHT_PMU_ARCH_SYSTEM_PMU` and `AMPERE_CORESIGHT_PMU_ARCH_SYSTEM_PMU` depend on it and enable vendor-specific attributes/behavior.
- Dependencies/integration: limited to `ARM64 || COMPILE_TEST`; vendor backends are layered rather than standalone.
- Risks/constraints: Ampere stanza indentation is inconsistent with surrounding tabs/spaces; no explicit `select` lines, so vendor modules will not pull in the base automatically outside dependency resolution.
- Study notes: this file shows the intended architecture: one generic driver plus pluggable implementer modules.
