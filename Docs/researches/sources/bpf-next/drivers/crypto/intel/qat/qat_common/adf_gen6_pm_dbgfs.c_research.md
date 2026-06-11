# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_pm_dbgfs.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_pm_dbgfs.c`
Purpose: implements Gen6 PM status reporting through debugfs using firmware PM info plus a live PM interrupt CSR read. Important symbols: `pm_fuse_rows`, `pm_info_rows`, `pm_ssm_rows`, `pm_csrs_rows`, `adf_gen6_print_pm_status()`, and `adf_gen6_init_dev_pm_data()`. Dependencies: DMA mapping, `adf_get_pm_info()`, PM table printers, and Gen6 PM masks from `adf_gen6_pm.h`. Integration role: attaches a Gen6-specific PM pretty-printer to `accel_dev->power_management`. Risks/study notes: simpler than Gen4 PM debugfs, with no software counters or host-msg state; it still assumes admin PM info fits in one page.
