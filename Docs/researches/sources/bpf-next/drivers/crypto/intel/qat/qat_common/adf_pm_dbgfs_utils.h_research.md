# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs_utils.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs_utils.h`
Purpose/role: table-row type and macros for mapping members of `icp_qat_fw_init_admin_pm_info` into printable PM debugfs entries. Important symbols: `PM_INFO_MEMBER_OFF()`, `PM_INFO_REGSET_ENTRY_MASK()`, `PM_INFO_REGSET_ENTRY32()`, and `struct pm_status_row`.
Dependencies/integration: consumed by PM debugfs implementations that render firmware-reported PM info. Risks/study notes: offset math is layout-sensitive because it converts struct member offsets to `u32` indices.
