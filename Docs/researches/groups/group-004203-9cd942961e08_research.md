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

## `sources/bpf-next/security/smack/smack_netfilter.c`

Small netfilter integration layer for Smack. It stamps outbound packets with the current socket’s outbound Smack secid using skb secmarks.

Purpose and integration role:
- Registers per-network-namespace netfilter hooks in `smack_nf_ip_init()`.
- `smack_ip_output()` runs on `NF_INET_LOCAL_OUT` for IPv4 and optionally IPv6, obtains `skb`’s full socket, reads `smk_out`, and writes `skb->secmark = skp->smk_secid`.
- Feeds the receive-side logic in `smack_lsm.c`, where `smack_from_skb()` prefers secmarks over CIPSO/NetLabel metadata.

Important symbols/configuration:
- `smack_nf_ops[]` defines outbound hooks with SELinux-first-equivalent priorities: `NF_IP_PRI_SELINUX_FIRST` / `NF_IP6_PRI_SELINUX_FIRST`.
- `smack_net_ops` uses `pernet_operations`, so hook registration is per net namespace.
- `smack_nf_ip_init()` is a no-op when `smack_enabled == 0`.

Dependencies:
- `smack_sock()` and `socket_smack` from `smack.h`.
- Netfilter hook registration APIs: `nf_register_net_hooks()`, `register_pernet_subsys()`.
- Consumers live elsewhere: receive path in `smack_socket_sock_rcv_skb()` and peer secid extraction in `smack_socket_getpeersec_dgram()`.

Risks:
- Only labels packets with an attached socket; locally generated packets without a socket bypass secmark assignment here.
- Outbound secmark correctness depends on `smk_out` being maintained correctly by socket create/relabel paths in `smack_lsm.c`.
- IPv6 support is build-gated and absent if `CONFIG_IPV6` is disabled.

Study notes:
- Read this together with `smack_from_skb()` and `smack_socket_sock_rcv_skb()` to understand secmark precedence over NetLabel/CIPSO.
- This file is narrow by design; almost all policy semantics live in `smack_lsm.c`.

## `sources/bpf-next/security/smack/smackfs.c`

Implements `smackfs`, the pseudo-filesystem control plane for loading and querying Smack policy and networking metadata.

Purpose and integration role:
- Exposes policy/state files such as `load`, `load2`, `cipso`, `ambient`, `netlabel`, `onlycap`, `ptrace`, `syslog`, and per-task variants like `load-self2` and `relabel-self`.
- Initializes filesystem registration and default network labeling state in `init_smk_fs()`.
- Provides the userspace-facing mutation path for rule tables, CIPSO mappings, single-label host tables, ambient label, and ptrace/syslog policy knobs consumed by `smack_lsm.c`.

Important symbols/configuration:
- Inode/file enumeration: `enum smk_inos`, `smk_fill_super()`, `smk_fs_type`.
- Rule parsing/writing: `smk_perm_from_str()`, `smk_fill_rule()`, `smk_parse_long_rule()`, `smk_write_rules_list()`.
- Rule storage mutation: `smk_set_access()` updates or inserts `struct smack_rule` under per-label or per-task rule lists.
- CIPSO/netlabel management: `smk_cipso_doi()`, `smk_set_cipso()`, `smk_unlbl_ambient()`, `smk_write_net4addr()`, `smk_write_net6addr()`.
- RCU-safe list replacement for label lists: `smk_list_swap_rcu()`, used by `onlycap`.
- Build-controlled knobs: `CONFIG_AUDIT` adds `logging`; `CONFIG_SECURITY_SMACK_BRINGUP` adds `unconfined`; `CONFIG_IPV6` adds `ipv6host`.

Dependencies:
- Depends on global Smack state from `smack.h`: `smack_known_list`, `smack_rule_cache`, `smack_onlycap_list`, `smack_known_*`, `smack_enabled`.
- NetLabel/CIPSO configuration APIs: `netlbl_cfg_*`, `smk_netlbl_mls()`, `netlbl_cache_invalidate()`.
- VFS helpers: `simple_fill_super()`, `get_tree_single()`, `seq_file`, `simple_transaction_*`, `kern_mount()`.

Risks and sharp edges:
- Parsing is intentionally permissive in some interfaces and format-sensitive in others; fixed-width and long-label formats coexist.
- Many writes are single-shot only (`*ppos == 0`); callers relying on partial writes will fail.
- Net4/net6 host lists are RCU-read and mutex-write; ordering by mask specificity is semantically important for first-match behavior.
- `smk_write_net6addr()` computes partial masks manually; this path deserves careful review for prefix correctness.
- Several control files can silently clear state on “invalid label” input as a feature (`onlycap`, `unconfined`, `relabel-self` workflows).

Study notes:
- Start with `smk_fill_super()` to see the public API surface, then trace individual file ops.
- For rule semantics, pair `smk_write_rules_list()` with `smk_set_access()` and the consumers in `smack_lsm.c`.
- For networking, read `ambient`, `cipso*`, `netlabel`/`ipv6host`, then compare with receive/send checks in `smack_lsm.c`.

## `sources/bpf-next/security/tomoyo/Kconfig`

Kconfig definitions for the TOMOYO LSM and its built-in policy/audit defaults.

Purpose and integration role:
- Declares the feature gate `CONFIG_SECURITY_TOMOYO` and several policy/audit tuning options that shape build-time behavior across the TOMOYO subsystem.
- Controls whether TOMOYO depends on a userspace loader or activates from built-in policy only.

Important symbols/configuration:
- `SECURITY_TOMOYO`: main boolean; depends on `SECURITY` and `NET`, selects `SECURITYFS`, `SECURITY_PATH`, `SECURITY_NETWORK`.
- `SECURITY_TOMOYO_MAX_ACCEPT_ENTRY`: default per-learning-mode append cap.
- `SECURITY_TOMOYO_MAX_AUDIT_LOG`: default in-memory audit log cap, relevant to `audit.c`.
- `SECURITY_TOMOYO_OMIT_USERSPACE_LOADER`: activates without invoking userspace policy loader.
- `SECURITY_TOMOYO_POLICY_LOADER` and `SECURITY_TOMOYO_ACTIVATION_TRIGGER`: default paths, disabled when loader omission is enabled.
- `SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING`: fuzzing-oriented mode; selects omit-loader and relaxes runtime policy modification checks.

Dependencies:
- Consumed by TOMOYO source/build logic, especially `Makefile` and runtime policy loading code outside this prompt.
- `MAX_AUDIT_LOG` directly informs the meaning of audit queue limits exposed in `audit.c`.

Risks:
- `INSECURE_BUILTIN_SETTING` explicitly weakens security invariants; research notes should treat it as a testing-only build.
- Loader omission materially changes boot-time activation timing and trust model.
- `NET` dependency signals TOMOYO expects networking support even though this file alone does not explain why.

Study notes:
- Read together with `security/tomoyo/Makefile` for build-time effects.
- Separate “policy source availability” concerns from “activation timing” concerns; they are split across distinct Kconfig options.

## `sources/bpf-next/security/tomoyo/Makefile`

Build rules for the TOMOYO security module, including generation of built-in policy C strings from policy files.

Purpose and integration role:
- Defines the TOMOYO object list and a generated header `builtin-policy.h`.
- Encodes policy files into `static char tomoyo_builtin_*[] __initdata` arrays consumed by TOMOYO initialization code elsewhere.

Important symbols/configuration:
- `obj-y = audit.o common.o ... util.o`: all compiled TOMOYO translation units.
- `targets += builtin-policy.h`: marks generated artifact.
- `quiet_cmd_policy` / `cmd_policy`: shell recipe that reads `profile`, `exception_policy`, `domain_policy`, `manager`, `stat` config files and emits escaped C string literals.
- Input precedence uses `$(firstword $(filter %/$x.conf %/$x.conf.default, $^) /dev/null)`, preferring local `.conf` over source-tree `.conf.default`.
- `ifndef CONFIG_SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING`: only `common.o` depends on generated builtin policy header when insecure builtin mode is off.

Dependencies:
- Relies on policy files under `$(obj)/policy/` or `$(src)/policy/`.
- The Kconfig symbol `CONFIG_SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING` changes whether built-in policy content is compiled into `common.o`.

Risks:
- Header generation is shell/sed-based; malformed policy text or escaping edge cases could affect generated C literals.
- Build output depends on whether policy files exist in the object tree versus source defaults, so reproducibility can vary by build environment.
- Because only `common.o` is forced to depend on the header in the normal case, policy embedding behavior should be traced there before assuming wider rebuild propagation.

Study notes:
- Useful when auditing boot-time built-in policy behavior or reproducing policy image differences between builds.
- The generated arrays are `__initdata`, so they are intended only for early initialization consumption.

## `sources/bpf-next/security/tomoyo/audit.c`

TOMOYO audit logging implementation: formatting, queueing, quota checks, and userspace read/poll support for `/sys/kernel/security/tomoyo/audit`.

Purpose and integration role:
- Builds structured audit records from `tomoyo_request_info`, including task credentials, object metadata, execve argv/envp snapshots, and domain name.
- Queues logs in an in-kernel linked list and exposes consumer-facing `read`/`poll` helpers.

Important symbols/configuration:
- `tomoyo_print_bprm()`: serializes `argv[]` and `envp[]` from `linux_binprm`, escaping bytes and truncating safely.
- `tomoyo_print_header()`: formats timestamp, profile/mode/grant status, task IDs/UIDs/GIDs, and optional path metadata.
- `tomoyo_init_log()`: assembles full multi-line log with optional exec or symlink context.
- Audit queue state: `struct tomoyo_log`, `tomoyo_log`, `tomoyo_log_lock`, `tomoyo_log_count`, `tomoyo_log_wait`.
- Policy decision: `tomoyo_get_audit()` selects grant/reject logging based on loaded profile config, category fallback, ACL condition overrides, and queue length.
- Emission/consumption: `tomoyo_write_log2()`, `tomoyo_write_log()`, `tomoyo_read_log()`, `tomoyo_poll_log()`.

Dependencies:
- Strong reliance on `common.h` for TOMOYO core types, profile/config lookups, memory quota accounting, path/domain helpers, and keyword tables.
- Uses current task credential helpers, `ktime_get_real_seconds()`, `poll_wait()`, and slab allocators.
- Queue pressure is bounded both by profile preference `TOMOYO_PREF_MAX_AUDIT_LOG` and global memory quotas `tomoyo_memory_quota[TOMOYO_MEMORY_AUDIT]`.

Risks:
- Logging can be suppressed by policy-not-loaded state, queue length caps, or memory quota exhaustion; absence of logs is not equivalent to absence of events.
- `tomoyo_print_bprm()` and `tomoyo_init_log()` can allocate substantial buffers on exec-heavy paths.
- Audit entry size accounting intentionally rounds allocations; quota behavior depends on allocator size classes, not just string length.
- Reader side pops entries destructively; this is a single-consumer queue model, not a replayable log.

Study notes:
- For behavior, read `tomoyo_get_audit()` first, then `tomoyo_write_log2()`.
- For exec auditing details, inspect how `tomoyo_print_bprm()` walks argument pages and how `tomoyo_init_log()` appends `exec={...}`.
- The exported audit file semantics are driven by `tomoyo_read_log()` plus `tomoyo_poll_log()`, not by seq_file.
