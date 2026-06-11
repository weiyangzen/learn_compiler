# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_tl.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_tl.c`
Purpose/role: defines GEN6 telemetry counter tables and populates `adf_tl_hw_data` with GEN6 layout sizes, counter arrays, ring-pair limits, and queue multipliers. Important symbols: `dev_counters`, `sl_util_counters`, `sl_exec_counters`, per-slice `*_cmdq_counters`, `cmdq_counters`, `rp_counters`, and `adf_gen6_init_tl_data()`.
Dependencies/integration: relies on `adf_telemetry.h`, `adf_tl_debugfs.h`, firmware slice-count layout from `icp_qat_fw_init_admin.h`, and offset macros that derive C-struct offsets into the DMA telemetry layout. Risks/study notes: array indexing is tied to `offsetof(struct icp_qat_fw_init_admin_slice_cnt, ...)`, so firmware/C layout drift would silently corrupt reporting; the static assertions only protect per-slice CMDQ array width, not semantic correctness of offsets.
