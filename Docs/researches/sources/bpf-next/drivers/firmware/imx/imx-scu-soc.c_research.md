# Research: sources/bpf-next/drivers/firmware/imx/imx-scu-soc.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/imx/imx-scu-soc.c`
Purpose: query SoC ID and unique ID from SCU and register them with the generic SoC bus. Important symbols are RPC message structs for `GET_CONTROL`/`UNIQUE_ID`, helpers `imx_scu_soc_id()`, `imx_scu_soc_uid()`, `imx_scu_soc_name()`, and exported initializer `imx_scu_soc_init()`. Dependencies: SCU RPC handle, device tree root `model`, and `soc_device_register()`. Integration role: identification layer invoked from SCU core probe. Risks/study notes: unknown SoC IDs map to string `"NULL"` rather than failing; revision formatting is a custom bitfield transformation.
