# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pm_debugfs.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pm_debugfs.c`
Purpose: provides a debugfs-backed PM status printer for Gen4 using admin FW PM info plus live CSR reads and software counters. Important symbols: the `pm_*_rows` tables, `adf_gen4_print_pm_status()`, and `adf_gen4_init_dev_pm_data()`. Dependencies: DMA mapping to fetch `icp_qat_fw_init_admin_pm_info`, helper formatters from `adf_pm_dbgfs_utils.h`, PM register macros, and `adf_get_pm_info()`. Integration role: populates `accel_dev->power_management.print_pm_status` and marks PM telemetry as present for debug tooling. Risks/study notes: it allocates full `PAGE_SIZE` buffers and assumes PM info fits within one page via `static_assert`; formatting is table-driven, so row/mask mismatches can silently misreport fields.
