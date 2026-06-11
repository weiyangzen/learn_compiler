# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_stat.c

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_stat.c`
- Purpose: exposes iSCSI target/session/login/logout/error statistics through ConfigFS read-only attributes backed by target/session state.
- Important symbols/config: repeated `CONFIGFS_ATTR_RO` tables for instance stats, session-failure stats, target-attribute/login/logout stats, and per-session counters; helper `container_of` accessors recover `iscsi_tiqn` or `iscsi_node_acl` from config groups.
- Dependencies/integration/risk/study: depends on ConfigFS, `iscsi_target_core.h`, and stats fields maintained elsewhere (`login_stats`, `sess_err_stats`, per-session atomics); locking is mixed (`spin_lock`, `spin_lock_bh`, no lock for some logout counters), so concurrency assumptions matter; study how displayed values map back to update sites such as login failure collection and connection timeout paths.
