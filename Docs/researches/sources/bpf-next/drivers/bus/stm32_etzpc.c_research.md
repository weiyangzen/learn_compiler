# Research: sources/bpf-next/drivers/bus/stm32_etzpc.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/stm32_etzpc.c`
- Purpose: STM32 ETZPC firewall controller. It validates that requested firewall IDs are configured as non-secure and attributed to Cortex-A7, registers itself as a firewall controller, filters/populates bus children, and then instantiates allowed child devices.
- Important symbols: `stm32_etzpc_grant_access()`, `ETZPC_DECPROT`, `ETZPC_HWCFGR`, `ETZPC_PROT_A7NS`, and `stm32_etzpc_probe()`.
- Dependencies/integration: uses STM32 firewall core APIs, one MMIO resource, DT match `"st,stm32-etzpc"`, and `of_platform_populate()` after access filtering.
- Risks/study notes: controller count is derived from hardware fields (`NUM_PER_SEC` + `NUM_AHB_SEC`); on failures after registration or bus population there is no unregister cleanup path; release-access is intentionally a no-op because ETZPC access is purely configuration-based.
