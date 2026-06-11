# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_aca.c

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_aca.c`
Purpose: implements ACA (Accelerator Check Architecture) collection, parsing, caching, dispatch, sysfs/debugfs exposure, and CPER generation for SMU-reported machine-check-style errors.

Important symbols/configuration:
- ACA hardware matching table `aca_hwid_mcatypes` maps logical ACA HWIP types to `(hwid, mcatype)`.
- Bank lifecycle helpers:
  - `aca_banks_init`, `aca_banks_add_bank`, `aca_banks_release`
  - `aca_smu_get_valid_aca_count`, `aca_smu_get_valid_aca_banks`
- Dispatch/parsing:
  - `aca_bank_hwip_is_matched`
  - `aca_bank_is_valid`
  - `aca_bank_parser`
  - `aca_dispatch_bank`, `aca_dispatch_banks`
- Error cache:
  - `aca_error_cache_log_bank_error`
  - `amdgpu_aca_get_error_data`
  - per-type lists protected by `struct aca_error.lock`
- Control/debug:
  - `amdgpu_aca_init/fini/reset`
  - `amdgpu_aca_add_handle/remove_handle`
  - `amdgpu_aca_set_smu_funcs`
  - `amdgpu_aca_smu_set_debug_mode`
  - debugfs files `aca_debug_mode`, `aca_ue_dump`, `aca_ce_dump`

Dependencies/integration:
- Depends on `amdgpu_aca.h` types, `amdgpu_ras.h`, and CPER helpers in `adev->cper`.
- Uses SMU callbacks via `struct aca_smu_funcs` to fetch bank counts/data and parse error codes.
- Integrates with RAS query/statistics via `struct ras_err_data`, `struct ras_query_context`, and `amdgpu_ras_error_statistic_*`.
- Adds sysfs files under the `ras` group on `adev->dev->kobj`.

Risks:
- Deferred errors are special-cased: `ACA_BANK_ERR_IS_DEFFERED` is intentionally spelled that way in both C and header; typo is part of API surface inside this code.
- `find_bank_error` groups only by `socket_id` and `die_id`; multiple bank origins within the same die/socket aggregate together.
- UE update suppression relies on `atomic_cmpxchg` and `amdgpu_ras_intr_triggered()`; repeated polling semantics are subtle.
- `amdgpu_aca_get_error_data` has a suspicious validity check: `if (aca_handle_is_valid(handle)) return -EOPNOTSUPP;` even though `aca_handle_is_valid` returns true for a non-empty, initialized-looking handle only when `mask` is nonzero and node list is empty check fails inverse; worth auditing carefully.

Study notes:
- The design is two-stage: SMU banks are fetched, then dispatched to per-HWIP handlers that parse and cache counts, then higher-level RAS queries drain the cache.
- CPER generation treats UEs and CEs differently: UEs mostly become separate records; CEs can be combined.
