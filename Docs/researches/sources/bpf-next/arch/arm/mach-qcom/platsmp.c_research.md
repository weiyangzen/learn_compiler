# Research: sources/bpf-next/arch/arm/mach-qcom/platsmp.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-qcom/platsmp.c`
Implements Qualcomm secondary CPU bring-up for several boot methods (`qcom,gcc-msm8660`, Cortex-A7 ACC, KPSS v1/v2) plus hotplug `cpu_die()`, using DT phandles, reg writes, delays, and `qcom_scm_set_cold_boot_addr()`. Dependencies are DT nodes (`qcom,acc`, `qcom,saw`, `next-level-cache`), SCM firmware, and SoC-specific register sequences; main risks are polling-free “magic” timing constants and one-time `cold_boot_done` state that assumes the power-up sequence never needs full replay.
