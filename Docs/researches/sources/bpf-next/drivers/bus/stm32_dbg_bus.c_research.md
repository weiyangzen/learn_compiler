# Research: sources/bpf-next/drivers/bus/stm32_dbg_bus.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/stm32_dbg_bus.c`
- Purpose: OP-TEE-backed STM32 debug-access bus. A TEE client driver opens a PTA context, while a platform driver registers a firewall controller that grants debug access based on approved profiles and then populates child devices.
- Important symbols: `struct stm32_dbg_bus`, global `stm32_dbg_bus_priv`, `stm32_dbg_pta_open_session()`, `stm32_dbg_bus_grant_access()`, platform probe `stm32_dbg_bus_plat_probe()`, and the TEE client probe/remove pair.
- Dependencies/integration: depends on OP-TEE client APIs, STM32 firewall controller APIs, DT child population, and the PTA UUID in `optee_dbg_bus_id_table[]`. Grant logic is delegated entirely to secure world via `PTA_CMD_GRANT_DBG_ACCESS`.
- Risks/study notes: design assumes a single global instance; platform and TEE drivers are loosely coupled by global state and `-EPROBE_DEFER`; there is no platform-driver remove hook to unregister the firewall controller or depopulate the platform bus, while the TEE remove path depopulates the TEE device instead.
