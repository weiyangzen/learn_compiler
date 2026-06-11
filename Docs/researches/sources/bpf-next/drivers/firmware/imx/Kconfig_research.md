# Research: sources/bpf-next/drivers/firmware/imx/Kconfig

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/imx/Kconfig`
Purpose: configuration for NXP i.MX firmware protocol drivers. Important options are `IMX_DSP`, `IMX_SCU`, and three SCMI protocol shims (`IMX_SCMI_CPU_DRV`, `IMX_SCMI_LMM_DRV`, `IMX_SCMI_MISC_DRV`) with `ARCH_MXC` defaults. Integration role: separates mailbox-based legacy SCU/DSP IPC from newer SCMI-backed protocol clients. Study note: `IMX_SCU` selects `SOC_BUS` because the SCU stack publishes SoC identity.
