# Research: sources/bpf-next/drivers/acpi/arm64/thermal_cpufreq.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/thermal_cpufreq.c`
- Purpose: ARM64 SoC-specific override for ACPI thermal CPU frequency reduction percentage.
- Important symbols/configuration: `SMCCC_SOC_ID_T241`, `acpi_arch_thermal_cpufreq_pctg()`.
- Dependencies: ACPI export boundary and `arm_smccc_get_soc_id_version()` via the included internal header chain.
- Integration role: returns `5` for NVIDIA Tegra241 and `0` otherwise, allowing architecture-specific throttling policy adjustments.
- Risks: hardcoded match on a single SoC ID; behavior for all other platforms is “no override”.
- Study notes: the function is exported, so other ACPI thermal code can query it without embedding SoC checks.
