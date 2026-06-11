# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_data.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_data.h`
Purpose: Gen4 hardware map and policy constants. Important symbols: BAR IDs, KPT counter frequency, max banks/rings, arbiter/admin offsets, watchdog values, ring-reset and coalescing constants, ERRSOU/ERRMSK offsets, rate-limiting offsets, PF2VM/VM2PF offsets, `struct adf_gen4_vfmig`, slice-mask enums, and public prototypes. Dependencies: `adf_accel_devices.h`, `adf_cfg_common.h`, `adf_dc.h`. Integration role: shared contract for Gen4 device, migration, PM, PF/VF, RAS, and telemetry code. Risks/study notes: many later modules treat these constants as ABI; `ADF_GEN4_ENA_THD_MASK_ERROR` is a sentinel bitmask, not a real hardware mask.
