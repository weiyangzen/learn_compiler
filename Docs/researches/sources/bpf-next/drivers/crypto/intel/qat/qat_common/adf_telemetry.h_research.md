# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_telemetry.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_telemetry.h`
Purpose/role: public telemetry subsystem types, constants, and APIs. Important symbols: `ADF_TL_DATA_WR_INTERVAL_MS`, `ADF_TL_TIMER_INT_MS`, `struct adf_tl_hw_data`, `struct adf_telemetry`, and the debugfs-gated API prototypes.
Dependencies/integration: shared by GEN-specific TL layout code and generic telemetry/debugfs code. Risks/study notes: `ADF_TL_SL_CNT_COUNT` is derived from the byte size of the firmware slice-count struct, so any layout change there changes iteration width here.
