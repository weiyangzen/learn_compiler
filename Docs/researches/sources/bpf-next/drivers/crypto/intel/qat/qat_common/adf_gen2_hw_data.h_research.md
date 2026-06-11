# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_data.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_data.h`
Purpose: declares Gen2 hardware constants and low-level helper prototypes. Important symbols: AE/function mapping offsets, admin/arbiter offsets, power-gating bits, default ring-to-service map, watchdog offsets/values, ECC-related offsets, interrupt offsets, and exported helper prototypes. Dependencies: `adf_accel_devices.h` and `adf_cfg_common.h`. Integration role: central register-map/header for Gen2 misc-bar and policy values. Risks/study notes: many values are fixed hardware contract; `ADF_NUM_HB_CNT_PER_AE` aliases `ADF_NUM_THREADS_PER_AE`, so heartbeat consumers assume one counter pair per thread.
