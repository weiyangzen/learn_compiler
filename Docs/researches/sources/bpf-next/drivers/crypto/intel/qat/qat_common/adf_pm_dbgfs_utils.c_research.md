# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs_utils.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs_utils.c`
Purpose/role: helper to print power-management register tables with upper- or lower-cased keys. Important symbols: `pm_scnprint_table()`, `adf_pm_scnprint_table_upper_keys()`, `adf_pm_scnprint_table_lower_keys()`, and `PM_INFO_MAX_KEY_LEN`.
Dependencies/integration: depends on table rows defined in `adf_pm_dbgfs_utils.h` and field extraction via `field_get()`. Risks/study notes: formatting assumes keys fit in a 21-byte temporary buffer and that register offsets index a `u32` array matching firmware/admin PM info layout.
