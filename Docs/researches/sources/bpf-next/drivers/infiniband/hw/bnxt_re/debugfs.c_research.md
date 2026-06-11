# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/debugfs.c

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/debugfs.c`
- Purpose: debugfs exposure for per-device info, per-QP summaries, congestion-control tuning, and CQ coalescing configuration.
- Important symbols: `qp_info_read()`, `bnxt_re_debug_add_qpinfo()`, `bnxt_re_cc_config_get/set()`, `info_show()`, `cq_coal_cfg_show/write()`, `bnxt_re_debugfs_add_pdev()`, and root registration helpers.
- Dependencies: Linux `debugfs`, `seq_file`, PCI access, and the `qplib` query/modify functions for CC parameters. Feature gating uses capability helpers such as `_is_cq_coalescing_supported()`.
- Integration role: operational introspection and limited runtime tuning surface for driver internals. It mirrors live `rdev` state rather than maintaining separate debug-only copies.
- Risks: `bnxt_re_configure_cc()` ignores the return value of `bnxt_qplib_modify_cc()`, so userspace may see a successful debugfs write even if HW update fails. `bnxt_re_debugfs_add_pdev()` allocates `cc_config_params` without a visible NULL check before dereference. CQ-coalescing debugfs writes only mutate cached `rdev->cq_coalescing` fields here; no visible immediate FW push occurs in this file.
- Study notes: per-QP files are named by hexadecimal QP number; CC parameters are exposed as one file per modify-mask bit/offset, which makes the debugfs layout effectively mirror firmware command fields.
