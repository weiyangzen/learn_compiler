# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs.c`
Purpose/role: creates a `pm_status` debugfs file that delegates rendering to device-specific power-management code. Important symbols: `pm_status_read()`, `pm_status_fops`, `adf_pm_dbgfs_add()`, and `adf_pm_dbgfs_rm()`.
Dependencies/integration: depends on `struct adf_pm` hooks stored in `accel_dev->power_management`. Risks/study notes: if `print_pm_status` is absent, `pm_status_read()` just returns `count`, which is an odd fallback and worth checking against expected debugfs read semantics.
