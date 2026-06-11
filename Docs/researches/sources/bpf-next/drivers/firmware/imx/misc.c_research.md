# Research: sources/bpf-next/drivers/firmware/imx/misc.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/imx/misc.c`
Purpose: client-side SCU RPC helpers for the MISC and PM services. Important symbols are exported `imx_sc_misc_set_control()`, `imx_sc_misc_get_control()`, and `imx_sc_pm_cpu_start()`, with small packed RPC structs per call. Dependencies: `<linux/firmware/imx/svc/misc.h>` and the core SCU RPC transport. Integration role: thin typed wrappers around `imx_scu_call_rpc()`. Study note: these helpers encode only request/response packing; policy lives in callers.
