# Research: sources/bpf-next/drivers/thermal/imx_sc_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/imx_sc_thermal.c`
- Purpose: thermal driver for i.MX SoCs where temperatures are fetched via the system controller firmware RPC interface rather than local registers.
- Key symbols: packed RPC message structs; `imx_sc_thermal_get_temp()` issues `IMX_SC_MISC_FUNC_GET_TEMP`; sensor list is a static table of SCU resource IDs.
- Dependencies/integration: requires `imx_scu_get_handle()` and `imx_scu_call_rpc()`, DT match data providing resource IDs, and `devm_thermal_of_zone_register()` per resource.
- Risks/study notes: global `thermal_ipc_handle` means one shared IPC context; probe silently skips sensors that lack zone descriptions (`-ENODEV`) but fails other registration errors.
