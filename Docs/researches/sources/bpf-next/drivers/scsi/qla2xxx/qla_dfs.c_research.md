# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_dfs.c

Source group: `group-003259-a3ba0a3fd46c`
Grouped report: `Docs/researches/groups/group-003259-a3ba0a3fd46c_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_dfs.c`
- Purpose: implements `debugfs` support for `qla2xxx`, exposing per-host, per-target, per-rport, firmware-resource, and FCE tracing state to developers/operators.
- Important symbols:
  - Global root management: `qla2x00_dfs_root`, `qla2x00_dfs_root_count`.
  - Per-rport accessors: `qla_dfs_rport_get/set`, macro-generated `DEFINE_DEBUGFS_ATTRIBUTE` wrappers, and `qla2x00_dfs_create_rport` / `qla2x00_dfs_remove_rport`.
  - Show handlers: `qla2x00_dfs_tgt_sess_show`, `qla2x00_dfs_tgt_port_database_show`, `qla_dfs_fw_resource_cnt_show`, `qla_dfs_tgt_counters_show`, `qla2x00_dfs_fce_show`, `qla_dfs_naqp_show`.
  - Writable controls: FCE toggle via `qla2x00_dfs_fce_write`; multi-queue active-count via `qla_dfs_naqp_write`.
  - Setup/teardown: `qla2x00_dfs_setup`, `qla2x00_dfs_remove`.
- Dependencies/configuration:
  - Uses `debugfs`, `seq_file`, DMA helpers, mailbox/wait helpers, queue-pair accounting, and NVMe-FC only when `CONFIG_NVME_FC` is enabled.
  - Feature gating is heavily adapter-family-based (`IS_QLA25XX/81XX/83XX/27XX/28XX`) and capability-based (`NVME_TARGET`, `qpairs_available`, `ql2xenforce_iocb_limit`).
- Integration role:
  - Bridges internal driver state into human-readable files under a per-driver root and per-host directory.
  - Per-rport tree surfaces session/login/NVMe fields from `struct fc_port`; host-level files surface target lists, firmware counts, counters, and tracing buffers.
  - FCE open/release deliberately pauses and resumes tracing so reads capture a stable snapshot.
- Risks:
  - `naqp` is created with mode `0400` but uses RW fops; visible intent and permissions differ.
  - `qla_dfs_naqp_write` uses `simple_strtoul`, unlike newer parsing used elsewhere.
  - Several outputs are intentionally lock-light estimates; comments explicitly say IOCB stats are approximate.
  - Most `debugfs_create_*` calls do not fail hard; setup returns `0` even after partial node creation failure.
- Study notes:
  - The macro layer (`DEFINE_QLA_DFS_RPORT_*`, `QLA_DFS_*`) is the main pattern for adding new debugfs nodes.
  - FCE handling is the most stateful path: user enable/disable, buffer allocation, firmware dump buffer adjustment, snapshot pause/resume.
