# Research: sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/Kconfig

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/Kconfig`
- Purpose: build-time menu for NXP i.MX vendor SCMI protocol extensions.
- Important symbols/config: toggles for `IMX_SCMI_BBM_EXT`, `IMX_SCMI_CPU_EXT`, `IMX_SCMI_LMM_EXT`, `IMX_SCMI_MISC_EXT`; each depends on SCMI protocol support or `COMPILE_TEST && OF`, with some extra driver dependencies.
- Dependencies/integration/risk/study notes: these are vendor protocol modules layered on top of the generic SCMI core. The dependency split shows that BBM is standalone while CPU/LMM/MISC expect additional platform-specific driver symbols.
