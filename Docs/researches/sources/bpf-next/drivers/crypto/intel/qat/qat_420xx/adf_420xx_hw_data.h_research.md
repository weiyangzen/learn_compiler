# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_420xx_hw_data.h

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_420xx_hw_data.h`
Purpose: constants and prototypes for QAT 420xx hardware-data initialization.

Important symbols/configuration:
- Engine counts/masks:
  - `ADF_420XX_MAX_ACCELENGINES`
  - `ADF_420XX_ACCELENGINES_MASK`
  - `ADF_420XX_ADMIN_AE_MASK`
- Error/parity masks for Gen4 RAS setup.
- Firmware file names:
  - `ADF_420XX_FW`, `ADF_420XX_MMP`, `ADF_420XX_SYM_OBJ`, `...`
- Rate-limiting constants and AE clock frequency `ADF_420XX_AE_FREQ`.
- Prototypes:
  - `adf_init_hw_data_420xx()`
  - `adf_clean_hw_data_420xx()`

Dependencies:
- `adf_accel_devices.h` for `struct adf_hw_device_data`.

Integration role:
- Centralizes 420xx-specific constants used by the implementation file and likely by adjacent QAT Gen4 code.

Risks:
- Constants encode ABI-like expectations for firmware naming and hardware topology; mismatches would break probe/runtime setup.

Study notes:
- `ADF_420XX_SSMFEATREN_MASK` documents exactly which parity/logging bits the driver enables.
