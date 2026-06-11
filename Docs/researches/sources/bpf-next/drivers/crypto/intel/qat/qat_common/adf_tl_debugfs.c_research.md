# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_tl_debugfs.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_tl_debugfs.c`
Purpose/role: telemetry debugfs frontend that computes aggregates from the history ring, prints device/ring-pair reports, and controls start/stop/RP selection. Important symbols: `tl_collect_values_{u32,u64}()`, `avg_array`, the `tl_calc_*()` family, `tl_print_dev_data()`, `tl_control_write()`, `adf_tl_dbg_change_rp_index()`, `tl_print_rp_data()`, and `adf_tl_dbgfs_add/rm()`.
Dependencies/integration: depends on telemetry history buffers, TL counter metadata, debugfs aux-number helpers, and service mapping for ring-pair reports. Risks/study notes: reads allocate temporary arrays per counter class, writes can restart telemetry live while holding `wr_lock`, and RP selection mutates firmware monitoring configuration, not just presentation.
