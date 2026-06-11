# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc.h`
Purpose: UMC constants, address/record structures, IP-function interface, and public UMC RAS APIs. Important symbols: `enum umc_memory_partition_mode`, `struct umc_mca_addr`, `struct umc_phy_addr`, `struct umc_bank_addr`, `struct ras_umc_ip_func`, `struct ras_umc_err_data`; integration role is the schema shared by UMC core logic, EEPROM serialization, and address translation code; study note: `rom_data` tracks persisted records while `ram_data` expands them into retire-able PFN sets for the current NPS mode.
