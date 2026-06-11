# Research: sources/bpf-next/security/smack/smack_lsm.c

Source group: `group-004203-9cd942961e08`
Grouped report: `Docs/researches/groups/group-004203-9cd942961e08_research.md`

## `sources/bpf-next/security/smack/smack_lsm.c`

Primary Smack LSM implementation. This file defines the security blobs, most policy checks, label/xattr handling, and the `smack_hooks[]` registration table that binds Smack into the kernel LSM framework.

Purpose and integration role:
- Central policy engine for task, inode, file, socket, IPC, keyring, audit, secctx, overlayfs copy-up, and `io_uring` decisions.
- Initializes label state in `smack_init()`, registers `DEFINE_LSM(smack)`, and chains device-time init to `init_smk_fs()` and `smack_nf_ip_init()`.
- Bridges persistent labels (`xattr`/mount options), runtime labels (`cred`, socket blobs, IPC blobs), and networking labels (`netlabel`, secmark, IPv4/IPv6 host rules).

Important symbols/configuration:
- Blob sizing: `smack_blob_sizes` allocates per-object security storage; `SMACK_INODE_INIT_XATTRS` drives xattr slot count.
- Mount parsing: `smk_mount_opts`, `match_opt_prefix()`, `smack_fs_context_*()`, `smack_set_mnt_opts()` implement `smackfsdef`, `smackfsroot`, `smackfstransmute`, etc.
- Bringup logging: `smk_bu_*()` exists only under `CONFIG_SECURITY_SMACK_BRINGUP`; it can downgrade denials into diagnostic logging paths.
- Inode labeling: `smk_fetch()`, `smack_d_instantiate()`, `smack_inode_init_security()`, `smack_inode_setsecurity()`, `smack_inode_post_setxattr()`.
- Task/cred lifecycle: `init_task_smack()`, `smack_cred_prepare()`, `smack_cred_transfer()`, `smack_kernel_act_as()`, `do_setattr()`.
- Access hooks: `smack_inode_permission()`, `smack_file_open()`, `smack_mmap_file()`, `smack_task_kill()`, `smack_ptrace_rule_check()`.
- Network handling: `smack_sk_alloc_security()`, `smack_socket_connect()`, `smack_socket_sock_rcv_skb()`, `smack_inet_conn_request()`, plus IPv6-only helpers behind `SMACK_IPV6_*`.

Dependencies:
- Heavy dependence on helpers/types from `smack.h`: label repository, access checks (`smk_access`, `smk_curacc`, `smk_tskacc`), auditing, secid conversion, and global labels like `smack_known_floor`.
- NetLabel/CIPSO via `netlbl_*`, `cipso_ipv4`, secmark, and IPv4/IPv6 packet parsing helpers.
- LSM core APIs: `LSM_HOOK_INIT`, `security_add_hooks`, `lsm_fill_user_ctx`, `__vfs_getxattr`, `__vfs_setxattr_locked`, `prepare_creds()/commit_creds()`.

Risks and sharp edges:
- Extremely stateful: inode/task/socket blobs, mount flags, and xattrs must stay synchronized; partial failures can leave subtle policy differences.
- Many code paths are config-gated (`CONFIG_AUDIT`, `CONFIG_KEYS`, `CONFIG_WATCH_QUEUE`, `CONFIG_IO_URING`, IPv6 options), so behavior varies materially by build.
- `smack_fs_context_dup()` copies string pointers, not deep copies; correctness depends on fs-context ownership/lifetime conventions.
- `smack_d_instantiate()` mixes filesystem-specific special cases, xattr fetches, and fallback labels; this is a high-risk area for policy surprises.
- Network logic merges secmark, NetLabel, ambient labels, host-label tables, and port-label tables; precedence is nontrivial and easy to misread.

Study notes:
- Best entry points: `smack_hooks[]`, then `smack_inode_permission()`, `smack_file_open()`, `smack_socket_connect()`, `smack_socket_sock_rcv_skb()`.
- For label persistence, trace `smack_inode_init_security()` -> xattr write -> `smack_d_instantiate()`/`smack_inode_setsecurity()`.
- For relabeling, compare `/proc`-style setters (`smack_setprocattr()`) with `LSM_ATTR_CURRENT` setters (`smack_setselfattr()`).
- For untrusted mounts, track `SMK_SB_UNTRUSTED` and how it blocks non-root labels on exec/mmap/inode permission.
