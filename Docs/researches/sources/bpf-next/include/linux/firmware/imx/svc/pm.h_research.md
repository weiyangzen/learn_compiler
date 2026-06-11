# Research: sources/bpf-next/include/linux/firmware/imx/svc/pm.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/imx/svc/pm.h`
- Purpose: SCU power-management service constants and function IDs.
- Important symbols: `enum imx_sc_pm_func`, power mode constants (`IMX_SC_PM_PW_MODE_*`), clock selectors (`IMX_SC_PM_CLK_*`), and parent-clock constants.
- Dependencies/integration: included from SCI clients to construct RPC requests for SCU PM services.
- Risks/study notes: mostly constants; several symbolic aliases overlap numerically (`IMX_SC_PM_CLK_CPU` and `IMX_SC_PM_CLK_PER` both `2`, etc.), so context determines meaning.
