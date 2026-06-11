# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mp1_v13_0.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mp1_v13_0.c`
Purpose: MP1/SMU transport adapter for RAS operations on MP1 IP v13.0 variants.

Important symbols/configuration:
- `pmfw_eeprom_msgs[]` maps rascore EEPROM commands to SMU message IDs.
- `mp1_v13_0_get_valid_bank_count()` and `mp1_v13_0_dump_valid_bank()` read ACA bank data through SMU messages.
- `mp1_v13_0_eeprom_send_msg()` forwards EEPROM-related SMU messages.
- `mp1_v13_0_get_ras_enabled_mask()` exposes firmware feature presence (`SMU_FEATURE_HROM_EN_BIT`).
- All SMU accesses are guarded by `down_read_trylock(&adev->reset_domain->sem)`.

Dependencies:
- Uses `amdgpu_smu_ras_send_msg`, `amdgpu_smu_ras_feature_is_enabled`, SMU message enums, and reset-domain synchronization.

Integration role:
- rascore’s MP1 backend for this IP version.

Risks:
- Returns `-RAS_CORE_GPU_IN_MODE1_RESET` when reset lock cannot be acquired; callers must treat that specially.
- `pmfw_eeprom_msgs[index]` assumes valid enum indexing.

Study notes:
- Register dumps are assembled from two 32-bit reads into a 64-bit value.
