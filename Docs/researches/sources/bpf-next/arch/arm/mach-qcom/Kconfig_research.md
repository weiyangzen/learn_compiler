# Research: sources/bpf-next/arch/arm/mach-qcom/Kconfig

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-qcom/Kconfig`
Introduces `ARCH_QCOM` for ARMv7 Qualcomm DT systems, selecting core IRQ/clock/pinctrl/SCM infrastructure, plus optional `ARCH_QCOM_RESERVE_SMEM`. Integration role is build-time feature gating; the notable detail is the ARM32-on-ARM64-firmware support note in help text.
