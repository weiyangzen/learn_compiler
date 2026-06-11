# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_fw_counters.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_fw_counters.h`
Purpose: minimal interface for firmware-counter debugfs lifecycle. Important symbols: forward declaration of `struct adf_accel_dev`, plus `adf_fw_counters_dbgfs_add()` and `adf_fw_counters_dbgfs_rm()`. Dependencies: none beyond the opaque device type. Integration role: lets device bring-up/teardown code optionally attach this debugfs endpoint. Risks/study notes: header is intentionally thin; semantics live entirely in the `.c` file.
