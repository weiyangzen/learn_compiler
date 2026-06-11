## `sources/bpf-next/security/lsm_syscalls.c`
- Purpose: thin syscall layer for the newer LSM userspace API. It maps attribute names to numeric IDs and forwards `lsm_set_self_attr`, `lsm_get_self_attr`, and `lsm_list_modules` to core security code.
- Important symbols: `lsm_name_to_attr()`, `SYSCALL_DEFINE4(lsm_set_self_attr, ...)`, `SYSCALL_DEFINE4(lsm_get_self_attr, ...)`, `SYSCALL_DEFINE3(lsm_list_modules, ...)`, `lsm_active_cnt`, `lsm_idlist`.
- Dependencies/integration: relies on `uapi/linux/lsm.h` for `LSM_ATTR_*` and on `security_setselfattr()` / `security_getselfattr()` implemented in `security/security.c`. `lsm_list_modules()` exposes active LSM IDs assembled by core LSM registration.
- Risks/study notes: `lsm_list_modules()` is strict about `flags == 0`, uses `get_user()`/`put_user()` for ABI-safe sizing, and returns element count rather than byte count. Keep it in sync with the core semantics in `security.c`.

## `sources/bpf-next/security/min_addr.c`
- Purpose: owns the effective low-address mmap floor used to protect low virtual memory from userspace mappings.
- Important symbols/config: globals `mmap_min_addr`, `dac_mmap_min_addr`, `CONFIG_DEFAULT_MMAP_MIN_ADDR`, optional `CONFIG_LSM_MMAP_MIN_ADDR`; helper `update_mmap_min_addr()` computes `max(dac, lsm)`.
- Dependencies/integration: wired into `/proc/sys/vm/mmap_min_addr` via `register_sysctl_init("vm", ...)`; write path goes through `mmap_min_addr_handler()` and `proc_doulongvec_minmax()`.
- Risks/study notes: only callers with `CAP_SYS_RAWIO` may write. The effective exported limit is not the sysctl value directly when `CONFIG_LSM_MMAP_MIN_ADDR` is set, so debugging mmap failures needs both compile-time and runtime values.

## `sources/bpf-next/security/safesetid/Kconfig`
- Purpose: Kconfig entry for the SafeSetID LSM.
- Important configuration: `CONFIG_SECURITY_SAFESETID`, depends on `SECURITY`, selects `SECURITYFS`, default `n`.
- Dependencies/integration: enables an LSM that constrains `set*uid`, `set*gid`, and related capability uses using a system-wide whitelist.
- Risks/study notes: help text makes clear this is not just syscall filtering; it also blocks auxiliary uses of `CAP_SETUID`/`CAP_SETGID` such as user namespace ID mapping setup.

## `sources/bpf-next/security/safesetid/Makefile`
- Purpose: build definition for SafeSetID.
- Important symbols/config: `obj-$(CONFIG_SECURITY_SAFESETID) := safesetid.o`; composite object sources are `lsm.o` and `securityfs.o`.
- Dependencies/integration: ties the Kconfig switch to the runtime LSM implementation plus its `securityfs` control plane.
- Study notes: there is no separate module split here; policy enforcement and policy file interface are linked into one built object.

## `sources/bpf-next/security/safesetid/lsm.c`
- Purpose: SafeSetID enforcement logic for UID/GID transitions and non-transition uses of `CAP_SETUID`/`CAP_SETGID`.
- Important symbols: global RCU policy pointers `safesetid_setuid_rules` / `safesetid_setgid_rules`; lookup helpers `_setid_policy_lookup()` and `setid_policy_lookup()`; hooks `safesetid_task_fix_setuid()`, `safesetid_task_fix_setgid()`, `safesetid_task_fix_setgroups()`, `safesetid_security_capable()`.
- Dependencies/integration: registers via `DEFINE_LSM(...)` with hook set `{ task_fix_setuid, task_fix_setgid, task_fix_setgroups, capable }`; exports LSM ID `LSM_ID_SAFESETID`; policy content is supplied from `securityfs.c`.
- Risks/study notes: blocked transitions kill the task with `SIGKILL` before returning `-EACCES`, so policy mistakes are fatal to callers. The capability hook allows `CAP_OPT_INSETID` flows through and rejects other uses once a policy constrains the caller. `setid_policy_lookup()` redundantly writes `pol->type` under RCU read-side access; it matches construction-time state but is worth noticing when reviewing concurrency.

## `sources/bpf-next/security/safesetid/lsm.h`
- Purpose: shared types and externs for the SafeSetID LSM.
- Important symbols: `enum sid_policy_type`, `kid_t` union, `enum setid_type`, `struct setid_rule`, `struct setid_ruleset`, `SETID_HASH_BITS`, `INVALID_ID`, exported RCU policy pointers, `safesetid_init_securityfs()`.
- Dependencies/integration: depends on kernel UID/GID wrappers (`kuid_t`, `kgid_t`) and generic hash table support. `struct setid_ruleset` is the in-memory policy exchanged between `lsm.c` and `securityfs.c`.
- Risks/study notes: `kid_t` is a tagged union, so correct interpretation depends entirely on `enum setid_type`. Reviewers should track type flow carefully when reading lookup code.

## `sources/bpf-next/security/safesetid/securityfs.c`
- Purpose: userspace policy management for SafeSetID through `securityfs`.
- Important symbols: parsers/builders `parse_policy_line()`, `handle_policy_update()`, `verify_ruleset()`, RCU cleanup `release_ruleset()`, file ops for `uid_allowlist_policy` and `gid_allowlist_policy`.
- Dependencies/integration: uses `securityfs_create_dir/file`, `file_ns_capable(..., CAP_MAC_ADMIN)`, RCU pointer replacement into `safesetid_setuid_rules` / `safesetid_setgid_rules`, and per-policy mutexes for update/read serialization.
- Risks/study notes: policy format is line-based `parent:child\n`. `verify_ruleset()` treats “constrained source can transition to unconstrained target” as insecure, logs a warning, auto-inserts a self-rule for the target, and returns `-EINVAL`; caller intentionally accepts that repaired policy. Duplicate entries are rejected with `-EEXIST`.

## `sources/bpf-next/security/security.c`
- Purpose: central LSM dispatch and object-blob management layer. It defines how hooks are registered, invoked, and exported across the kernel.
- Important symbols: global state `lsm_active_cnt`, `lsm_idlist`, `blob_sizes`; static-call infrastructure `LSM_STATIC_CALL`, `call_int_hook`, `call_void_hook`, `lsm_for_each_hook`; blob alloc helpers like `lsm_blob_alloc()`, `lsm_cred_alloc()`, `lsm_inode_alloc()`; syscall-facing helpers `security_getselfattr()` / `security_setselfattr()`.
- Dependencies/integration: this file is the bridge between every subsystem and registered LSMs. Visible wrappers cover creds, tasks, VFS/inodes, files, sockets/networking, keys, audit, BPF, xfrm, perf, io_uring, block devices, and the new self-attribute ABI used by `lsm_syscalls.c`.
- Risks/study notes: many wrappers short-circuit on `IS_PRIVATE(...)`, so private/internal inodes bypass LSM checks by design. The self-attribute ABI is size-sensitive: `security_getselfattr()` accumulates variable-length `struct lsm_ctx` records and can return `-E2BIG` after still updating total size; `security_setselfattr()` validates embedded lengths against the copied user buffer before dispatching by LSM ID. For study, start with the hook macros, then object allocation/free lifecycles, then a few representative wrappers such as `security_inode_*`, `security_file_*`, and `security_socket_*`.

## `sources/bpf-next/security/selinux/Kconfig`
- Purpose: SELinux feature and tuning configuration.
- Important configuration: `CONFIG_SECURITY_SELINUX` depends on `SECURITY_NETWORK && AUDIT && NET && INET` and selects `NETWORK_SECMARK`. Optional knobs include boot disable support, development/permissive behavior, AVC stats, sidtab/AVC hash sizes, SID-to-string cache size, and debug logging.
- Dependencies/integration: hash-size options directly tune structures used in SELinux core code such as the AVC and sidtab. Development mode changes default boot behavior to permissive unless `enforcing=1` is passed.
- Risks/study notes: several options change operational characteristics rather than just build size. `SECURITY_SELINUX_DEBUG` is explicitly for kernel developers and expects `CONFIG_DYNAMIC_DEBUG` for practical control.

## `sources/bpf-next/security/selinux/Makefile`
- Purpose: SELinux build recipe, including generated headers.
- Important symbols/config: `obj-$(CONFIG_SECURITY_SELINUX) := selinux.o`; `ccflags-y` adds SELinux include roots; `selinux-y` lists core objects; conditional additions for XFRM, NetLabel, InfiniBand, and IMA; generated headers `flask.h` and `av_permissions.h` built by host tool `genheaders`.
- Dependencies/integration: all SELinux C objects depend on generated `flask.h`; host build uses `genheaders.c` with headers under `security/selinux/include`.
- Risks/study notes: this Makefile encodes a generated-header dependency workaround for older `make`; the comments explain where grouped-target support would simplify it.

## `sources/bpf-next/security/selinux/avc.c`
- Purpose: SELinux Access Vector Cache implementation, including lookup, insert/update, reclaim, extended permissions, and audit integration.
- Important symbols: cache structures `avc_entry`, `avc_node`, `avc_cache`, `selinux_avc`; sizing macros `AVC_CACHE_SLOTS`, `AVC_DEF_CACHE_THRESHOLD`, `AVC_CACHE_RECLAIM`; fast paths `avc_lookup()`, `avc_has_perm_noaudit()`, `avc_has_perm()`, `avc_has_extended_perms()`; slow paths `avc_compute_av()`, `avc_insert()`, `avc_update_node()`, `slow_avc_audit()`.
- Dependencies/integration: depends on SELinux security-server helpers like `security_compute_av()`, `security_compute_xperms_decision()`, `security_sid_to_context()`, class metadata from `classmap.h`, tracepoints from `trace/events/avc.h`, and generic audit infrastructure.
- Risks/study notes: read-side lookup is RCU-based while updates use per-bucket spinlocks and RCU replacement/free. Extended permissions are layered on top of normal AV decisions and only materialized when needed. Reclaim is opportunistic and non-LRU despite the hint name. For study, trace the miss path: `avc_has_perm*()` -> `avc_compute_av()` -> `avc_insert()` -> later `avc_denied()` / audit.

## `sources/bpf-next/security/selinux/genheaders.c`
- Purpose: host-side code generator that emits SELinux compile-time headers `flask.h` and `av_permissions.h`.
- Important symbols: `struct security_class_mapping`, included data tables `classmap.h` and `initial_sid_to_string.h`, helper `stoupperx()`, `main()` generation logic.
- Dependencies/integration: invoked from the SELinux Makefile as `genheaders`; output headers define security class IDs, initial SID IDs, a socket-class helper, and per-class permission bitmasks consumed by SELinux kernel code.
- Risks/study notes: generator hard-fails if a class declares more than 32 permissions because access vectors are emitted as `1U << j`. Output is entirely data-driven from the included tables, so changing policy-class metadata affects kernel ABI-facing constants at build time.
