# Research: sources/bpf-next/include/target/iscsi/iscsi_target_stat.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/target/iscsi/iscsi_target_stat.h`
- Purpose: statistics-facing companion header for iSCSI target objects, especially configfs-exported session/login/logout/error counters.
- Important symbols/configuration: extern `config_item_type` declarations define default configfs groups for WWN/session stats. Error/login failure codes such as `ISCSI_SESS_ERR_DIGEST` and `ISCSI_LOGIN_FAIL_AUTHENTICATE` are the public taxonomy for stats updates.
- Key data structures: `iscsi_sess_err_stats`, `iscsi_login_stats`, and `iscsi_logout_stats` all embed spinlocks around mutable counters and “last failure” fields. Login stats also preserve initiator socket address/family and initiator name.
- Dependencies/integration: relies on `ISCSI_IQN_LEN` from the core header inclusion chain; intended to be embedded into `iscsi_tiqn` and exposed through configfs/stat code referenced by the extern `config_item_type`s.
- Risks/study notes: stats structures are cacheline aligned and lock-protected, implying frequent update paths. “Last failure” fields capture significant debugging context but also create races if read without locking in implementation code.
