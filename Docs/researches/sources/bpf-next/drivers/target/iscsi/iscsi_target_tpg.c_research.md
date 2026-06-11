# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_tpg.c

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_tpg.c`
- Purpose: manages iSCSI Target Portal Groups: allocation, activation/deactivation, discovery TPG setup, network portal attach/detach, and mutable TPG attributes.
- Important symbols/config: `iscsit_load_discovery_tpg` creates the special discovery TPG and relaxes `AuthMethod` to `"CHAP,None"`; `iscsit_tpg_add_portal_group` / `iscsit_tpg_enable_portal_group` build normal TPGs and enforce authentication policy; `iscsit_tpg_add_network_portal` / `iscsit_tpg_del_network_portal` manage `iscsi_np` references and parent/child transport variants.
- Dependencies/integration/risk/study: integrates with target core registration, login-thread reset helpers, parameter negotiation defaults, and node attributes; locking spans mutexes, spinlocks, krefs, and completion-based teardown; risks include state rollback gaps on failure paths and string-based `AuthMethod` rewriting in `iscsit_ta_authentication`, which edits comma-separated values manually.
