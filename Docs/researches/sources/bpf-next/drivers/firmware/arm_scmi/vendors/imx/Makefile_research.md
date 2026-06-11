# Research: sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/Makefile

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/Makefile`
- Purpose: build mapping for i.MX SCMI vendor modules.
- Important symbols/config: `obj-$(CONFIG_IMX_SCMI_*) += imx-sm-*.o` for BBM, CPU, LMM, and MISC.
- Dependencies/integration/risk/study notes: purely ties Kconfig options to module objects; useful when tracing module names mentioned in Kconfig help into actual source files.
