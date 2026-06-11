# Research: sources/bpf-next/include/linux/firmware/imx/sm.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/imx/sm.h`
- Purpose: SCMI-based i.MX misc/CPU/LMM control API.
- Important symbols: SoC-specific control IDs (`SCMI_IMX95_CTRL_*`, `SCMI_IMX94_CTRL_*`, `SCMI_IMX952_CTRL_*`), misc control getters/setters, CPU start/status/reset-vector APIs, `enum scmi_imx_lmm_op`, and LMM operation/info/reset-vector calls.
- Dependencies/integration: layered on top of `linux/scmi_imx_protocol.h`; split by driver configs `CONFIG_IMX_SCMI_MISC_DRV`, `CONFIG_IMX_SCMI_CPU_DRV`, `CONFIG_IMX_SCMI_LMM_DRV`.
- Risks/study notes: this is not SCU IPC; it is SCMI-facing. Control IDs are SoC-specific constants, so misuse across families is a realistic integration risk. There is a visible typo in the comment: “shutdown pperation”.
