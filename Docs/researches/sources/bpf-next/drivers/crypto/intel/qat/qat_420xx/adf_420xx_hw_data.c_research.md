# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_420xx_hw_data.c

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_420xx_hw_data.c`
Purpose: device-specific hardware description and service/firmware mapping for Intel QAT 420xx.

Important symbols/configuration:
- Firmware object tables:
  - `adf_420xx_fw_objs[]`
  - service-specific configs like `adf_fw_cy_config`, `adf_fw_dc_config`, `adf_fw_dcc_config`
- AE group masks: `ADF_AE_GROUP_0..4`
- Capability construction:
  - `get_ae_mask()`
  - `update_ae_mask()`
  - `get_accel_cap()`
- Firmware/UOF selection helpers:
  - `uof_get_num_objs()`
  - `get_fw_config()`
  - `uof_get_name_420xx()`
  - `uof_get_obj_type()`
  - `uof_get_ae_mask()`
  - `get_ena_thd_mask()`
- Hardware-data initializer:
  - `adf_init_hw_data_420xx()`
  - `adf_clean_hw_data_420xx()`

Dependencies:
- QAT common headers/APIs: admin, bank state, config services, Gen4 config/CSR/PFVF/PM/RAS/TL/VF migration, timers.
- PCI config-space reads for capability fuse bits.
- Service selection via `adf_get_service_enabled(accel_dev)`.

Integration role:
- Fills an `adf_hw_device_data` vtable/descriptor with Gen4/420xx-specific values: ring topology, firmware names, interrupt handlers, admin comms, PM, reset, rate limiting, telemetry, error masks, and capability masks.
- Determines which firmware objects get loaded onto which accelerator-engine groups depending on the configured service mix.

Risks:
- Many switch statements default to zero/NULL on unknown service selections; callers must handle unsupported service modes carefully.
- `get_accel_cap()` mutates `ae_mask` as a side effect through `update_ae_mask()`, so capability queries are not purely observational.
- `get_rp_group()` special-cases `ADF_AE_GROUP_2` depending on whether the active firmware config pointer equals `adf_fw_cy_config`.

Study notes:
- Capability masking is two-stage:
  1. fuse bits disable slices/features,
  2. selected service configuration limits which AEs are actually used.
- DCC mode retains some symmetric capabilities only for chaining, then explicitly removes `ICP_ACCEL_CAPABILITIES_CRYPTO_SYMMETRIC`.
