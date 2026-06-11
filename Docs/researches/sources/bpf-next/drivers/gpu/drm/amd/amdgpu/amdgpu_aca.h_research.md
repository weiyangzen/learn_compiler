# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_aca.h

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_aca.h`
Purpose: public internal definitions for ACA register decoding, error types, handle registration, and SMU callback interfaces.

Important symbols/configuration:
- Register field extractors:
  - `ACA_REG__STATUS__*`
  - `ACA_REG__IPID__*`
  - `ACA_REG__MISC0__*`
  - `ACA_REG__SYND__ERRORINFORMATION`
- Error grouping:
  - `enum aca_error_type`: `UE`, `CE`, `DEFERRED`
  - `enum aca_smu_type`: `UE`, `CE`
- Matching and transport structs:
  - `struct aca_bank`, `aca_banks`, `aca_bank_info`
  - `struct aca_handle`, `aca_handle_manager`
  - `struct aca_bank_ops`
  - `struct aca_smu_funcs`
  - `struct amdgpu_aca`
- Macro `ACA_BANK_ERR_IS_DEFFERED(bank)` classifies deferred/poison cases.

Dependencies/integration:
- Used by `amdgpu_aca.c` and any per-source RAS/ACA handlers registering with `amdgpu_aca_add_handle`.
- Forward-declares `ras_err_data` and `ras_query_context`, keeping this header lighter than `amdgpu.h`.

Risks:
- Field extraction macros assume register format stability.
- `ACA_ERROR_*_MASK` depends on `BIT_MASK(...)`; correctness depends on that macro’s definition elsewhere.
- `ACA_HWIP_TYPE_UNKNOW` is misspelled; callers must match the exact token.

Study notes:
- This header is the ACA contract: SMU providers fill `struct aca_smu_funcs`, IP-specific consumers provide `struct aca_bank_ops`.
- `socket_id`/`die_id` are derived from `IPID` encoding, not from PCI topology.
