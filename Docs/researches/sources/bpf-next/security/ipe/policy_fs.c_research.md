# Research: sources/bpf-next/security/ipe/policy_fs.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/policy_fs.c`
- Purpose: implements per-policy `securityfs` directories and nodes for reading metadata/content and controlling activation, update, and deletion.
- Important symbols: read handlers for `pkcs7`, `policy`, `name`, `version`; write/read handlers for `active`; `update_policy()`, `delete_policy()`; `policy_subdir[]`; `ipe_new_policyfs_node()` and `ipe_del_policyfs_node()`.
- Dependencies/config: uses inode locking, `policy_root`, active-policy RCU pointer, policy lock, and policy lifecycle helpers.
- Integration role: object-specific control plane under `securityfs/ipe/policies/<name>/`.
- Risks/study notes: update path always treats uploaded data as PKCS7 by calling `ipe_update_policy(root, NULL, 0, copy, len)`; delete refuses removal of the currently active policy and nulls `i_private` before RCU grace-period cleanup.
