# Research: sources/bpf-next/include/linux/firmware/imx/svc/misc.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/imx/svc/misc.h`
- Purpose: public SCU MISC service API and function IDs.
- Important symbols: `enum imx_misc_func`, `imx_sc_misc_set_control()`, `imx_sc_misc_get_control()`, and `imx_sc_pm_cpu_start()`.
- Dependencies/integration: includes `sci.h`, so it nests within the broader SCU service model; real implementations only exist with `CONFIG_IMX_SCU`.
- Risks/study notes: naming is slightly surprising because `imx_sc_pm_cpu_start()` lives in the MISC service header. Callers need the SCU IPC handle, so this is a thin RPC shim, not a standalone subsystem.
