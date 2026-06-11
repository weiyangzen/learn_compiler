# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/uefi.c

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/uefi.c`
- Implements EFI variable access and nearly all UEFI-backed platform configuration ingestion: PNVM/reduced-power packages, STEP, SGOM, UATS/UNEB, SAR/geo/PPAG/TAS tables, SPLC/MCC/ECKV/WBEM, DSM cache loading, puncturing, DSBR, and PHY filter loading. Core helpers are `iwl_uefi_get_variable()` and the size-validating wrappers.
- This is a major bridge from firmware runtime state to platform BIOS policy, heavily populating `iwl_fw_runtime` caches defined in `runtime.h`/`regulatory.h`. Risks/study points: revision and exact-size checks are strict; some getters return `-EINVAL` even for “not found” cases after wrapper normalization; DSM caches are loaded once and only marked valid after full table validation; SGOM sanitizes nibble-encoded geo-profile indices against `geo_num_profiles`; `iwl_uefi_get_tas_table()` returns `enabled` as its success value rather than pure `0/-errno`.
