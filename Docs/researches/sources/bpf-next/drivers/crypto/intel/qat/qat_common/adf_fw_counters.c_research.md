# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_fw_counters.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_fw_counters.c`
Purpose: implements a debugfs `fw_counters` file that snapshots per-AE firmware request/response counters for a started QAT device. Important symbols: `adf_fw_counters`, `adf_ae_counters`, `adf_fw_counters_get()`, seq-file callbacks, and `adf_fw_counters_dbgfs_add/rm()`. Dependencies: Linux debugfs/seq_file APIs, device state helpers like `adf_dev_started()`, hardware masks from `adf_hw_device_data`, and `adf_get_ae_fw_counters()`. Integration role: allocates a transient table at file open, fills it from non-admin AEs only, and frees it on release. Risks/study notes: open-time snapshot means counters are not live-updating during a read; `hweight_long(ae_mask)` must stay consistent with `ae_count`; error handling is careful but the `seq_release` line formatting is odd and worth double-checking in upstream style review.
