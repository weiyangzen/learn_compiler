# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu10_smumgr.c

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu10_smumgr.c`
Purpose: SMU10 manager for Raven-era SOC15 hardware. It provides MP1 message transport, allocates host-visible SMU tables, verifies the driver/firmware interface version, and exposes a small SMU table transfer API.

Important symbols/configuration: `MAX_SMU_TABLE` backing store is used for `SMU10_WMTABLE` and `SMU10_CLOCKTABLE`. Message helpers are `smu10_wait_for_response`, `smu10_send_msg_to_smc`, and `smu10_send_msg_to_smc_with_parameter`; table transfers are `smu10_copy_table_from_smc` and `smu10_copy_table_to_smc`. `smu10_smu_init` allocates VRAM/GTT BOs for `Watermarks_t` and `DpmClocks_t`.

Dependencies: uses SOC15 register macros (`RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`), amdgpu BO/HDP helpers, SMU10 firmware interface constants (`PPSMC_MSG_*`, `TABLE_*`, `SMU10_DRIVER_IF_VERSION`), and the generic `smumgr` message wrapper.

Integration role: unlike Polaris/SMU7 table-by-offset programming, SMU10 talks to firmware through explicit shared DRAM tables. Higher layers use the function table `smu10_smu_funcs` for message transport and `smc_table_manager`.

Risks: both send-message functions log firmware-side failures but still return `0`, so callers may treat failed SMU commands as success. `smu10_verify_smc_interface` tolerates exactly two interface versions; that is deliberate but brittle. Cleanup only frees two table entries, so adding new table IDs requires matching finalization work.

Study notes: the pattern here is “allocate BO -> tell SMU host physical address -> request transfer.” This is a clear contrast with SMU7’s direct SRAM writes.
