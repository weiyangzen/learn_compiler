# Research: sources/bpf-next/drivers/soc/imx/soc-imx9.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/imx/soc-imx9.c`
- Purpose: i.MX9-family SoC registration driver that obtains SoC id, revision, and 128-bit UID from an SMC call.
- Important symbols/config: `IMX_SIP_GET_SOC_INFO`, macros `SOC_ID`, `SOC_REV_MAJOR`, `SOC_REV_MINOR`, and init path `imx9_soc_init()` that self-registers a platform device/driver pair on matching DT machines.
- Dependencies/integration: relies on ARM SMCCC and DT machine matching for `fsl,imx93/imx94/imx95/imx952`.
- Risks/study notes: success depends entirely on firmware implementing the SIP call and returning `SMCCC_RET_SUCCESS`; there is no fallback fuse-read path.
