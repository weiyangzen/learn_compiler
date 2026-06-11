# Research: sources/bpf-next/tools/testing/selftests/safesetid/safesetid-test.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/safesetid/safesetid-test.c`
Purpose: end-to-end SafeSetID LSM test that writes allowlist policies, mutates identities/capabilities, and validates `setuid/setgid/setgroups` plus user-namespace mapping restrictions. Important symbols: policy constants/UGIDs, `ensure_*_exists()`, `ensure_securityfs_mounted()`, `write_uid_policies()/write_gid_policies()`, `test_userns()`, `test_setuid()/test_setgid()/test_setgroups()`, `drop_caps()`. Dependencies/integration: requires root, `securityfs`, `CONFIG_SAFESETID`, libcap, writable `/sys/kernel/security/safesetid/*`, and it edits `/etc/passwd` and `/etc/group` to create synthetic identities. Risks/study notes: intentionally invasive and non-cleaning; it persists users/groups and policies, uses raw `clone(SYS_clone, CLONE_NEWUSER, NULL)`, and mixes capability retention with UID/GID transitions, so it is powerful but potentially brittle on constrained test systems.
