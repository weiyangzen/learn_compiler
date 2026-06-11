# Research: sources/bpf-next/security/selinux/selinuxfs.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/selinuxfs.c`
Purpose: implements `selinuxfs`, the pseudo-filesystem userspace uses to inspect policy state, load policy, toggle enforcing, query computed labels/access decisions, edit booleans, and read status/policy blobs.

Important symbols/configuration: `enum sel_inos` defines stable inode roles; `selinux_fs_info` tracks dynamic boolean/class directories and pending boolean state; file ops expose nodes like `load`, `enforce`, `policy`, `status`, `booleans/*`, `class/*`, `policy_capabilities/*`; policy replacement uses temporary `.swapover` directories and `d_exchange()` to atomically swap boolean/class trees.

Dependencies/integration: ties together AVC, audit, IMA measurement, status-page mmap support, policy load/commit/cancel APIs, security server queries, and VFS helpers; `init_sel_fs()` registers/mounts the filesystem and captures the `null` special file path in `selinux_null`.

Risks/study notes: many interfaces are permission-gated through SELinux itself (`avc_has_perm` against `SECINITSID_SECURITY`); several legacy writes are intentionally accepted-but-ignored with `pr_err_once`; policy load is multi-phase and must keep selinuxfs dynamic metadata in sync with the committed policy; there is heavy VFS lifetime/rename complexity here.
