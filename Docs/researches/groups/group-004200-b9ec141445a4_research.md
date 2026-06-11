## `sources/bpf-next/security/selinux/hooks.c`
- Purpose: the main SELinux LSM implementation file; it defines global state, boot parameter parsing, object-label initialization, permission helpers, and the full `security_hook_list` registration used by the kernel LSM framework.
- Important symbols/configuration: `selinux_state`, `selinux_secmark_refcount`, `selinux_hooks[]`, `selinux_blob_sizes`, `DEFINE_LSM(selinux)`, `selinux_init()`, `selinux_complete_init()`, and many `CONFIG_*` gates (`CONFIG_BPF_SYSCALL`, `CONFIG_NETFILTER`, `CONFIG_IO_URING`, `CONFIG_KEYS`, `CONFIG_SECURITY_INFINIBAND`, `CONFIG_SECURITY_NETWORK_XFRM`).
- Dependencies: heavy use of SELinux internals (`avc.h`, `objsec.h`, `netif.h`, `netnode.h`, `netport.h`, `ibpkey.h`, `netlabel.h`, `avc_ss.h`) plus VFS, networking, binder, IPC, BPF, IMA-adjacent policy state, and kernel LSM hook APIs.
- Integration role: this is the dispatch layer between kernel events and SELinux policy decisions. It converts kernel objects into SELinux classes/SIDs, calls `avc_has_perm*()` or security-server helpers, updates object blobs, and wires SELinux into mount, inode, file, task, socket, IPC, BPF, perf, io_uring, and netfilter paths.
- Notable mechanics: lazy inode labeling via `inode_doinit_with_dentry()`, mount-option parsing/validation via `selinux_add_opt()` and `selinux_set_mnt_opts()`, task-side directory AVC microcache in `task_security_struct`, socket class mapping in `socket_type_to_security_class()`, and exec transition handling in `selinux_bprm_creds_for_exec()`.
- Risks: very high change-surface; many policycap-dependent branches alter behavior at runtime, label initialization is intentionally racy then repaired under locks, and compile-time guardrails (`BUILD_BUG_ON`, `#error` for new caps/PF values) mean enum growth elsewhere must be synchronized here.
- Study notes: trace a few end-to-end paths rather than reading linearly: mount setup, inode label load from xattr/genfs, `execve` SID transition, `file_open`/`file_permission`, `socket_bind/connect/rcv_skb`, and BPF token enforcement.

## `sources/bpf-next/security/selinux/ibpkey.c`
- Purpose: caches Infiniband PKEY-to-SID mappings so per-access permission checks do not repeatedly query policy.
- Important symbols: `SEL_PKEY_HASH_SIZE`, `SEL_PKEY_HASH_BKT_LIMIT`, `struct sel_ib_pkey`, `sel_ib_pkey_sid()`, `sel_ib_pkey_sid_slow()`, `sel_ib_pkey_flush()`, `sel_ib_pkey_init()`.
- Dependencies: `ibpkey.h` API, `objsec.h` for `pkey_security_struct`, RCU lists/spinlocks, and `security_ib_pkey_sid()` from the security server.
- Integration role: used from the Infiniband hook path in `hooks.c` (`selinux_ib_pkey_access()`), and flushed on AVC policy reset by `selinux_lsm_notifier_avc_callback()`.
- Risks: cache buckets are capped by dropping the tail entry rather than true LRU; slow-path lookup runs under `spin_lock_irqsave()`, so any future policy lookup path must remain non-sleeping; duplicate inserts are prevented by recheck under the lock.
- Study notes: this mirrors SELinux’s network SID caches conceptually; compare with `netif/netnode/netport` implementations if studying cache patterns.

## `sources/bpf-next/security/selinux/ima.c`
- Purpose: measures SELinux runtime state and active policy data through the IMA subsystem.
- Important symbols: `selinux_ima_collect_state()`, `selinux_ima_measure_state_locked()`, `selinux_ima_measure_state()`.
- Dependencies: `security.h` for state/policy access, `policycap` names/state, `ima_measure_critical_data()`, and `security_read_state_kernel()` for policy export.
- Integration role: provides attestation/measurement coverage for SELinux configuration (`initialized`, `enforcing`, `checkreqprot`, policycaps) and a hash of the loaded policy after initialization.
- Risks: measurement only covers what this file serializes; policy measurement is skipped before initialization; buffer sizing depends on `__POLICYDB_CAP_MAX` and `selinux_policycap_names[]` staying aligned.
- Study notes: the locked variant requires `selinux_state.policy_mutex`; callers that already hold policy state locks should use it to avoid lock inversion.

## `sources/bpf-next/security/selinux/include/audit.h`
- Purpose: public SELinux-internal interface for audit-rule support tied to LSM audit hooks.
- Important symbols: `selinux_audit_rule_avc_callback()`, `selinux_audit_rule_init()`, `selinux_audit_rule_free()`, `selinux_audit_rule_match()`, `selinux_audit_rule_known()`.
- Dependencies: kernel audit types (`audit.h`) and LSM property representation.
- Integration role: declarations consumed by hook registration in `hooks.c` and by SELinux audit rule implementation elsewhere.
- Risks: interface is narrow but rule lifecycle is manual; callers must pair init/free correctly.
- Study notes: useful when tracing how SELinux-specific audit fields are attached to generic audit rules.

## `sources/bpf-next/security/selinux/include/avc.h`
- Purpose: primary interface to the Access Vector Cache, including permission checks, audit helpers, callbacks, and stats.
- Important symbols: `avc_has_perm()`, `avc_has_perm_noaudit()`, `avc_has_extended_perms()`, `avc_audit_required()`, `avc_audit()`, `AVC_CALLBACK_*`, `AVC_EXT_IOCTL`, `AVC_EXT_NLMSG`, `avc_policy_seqno()`.
- Dependencies: SELinux class/permission definitions (`flask.h`, `av_permissions.h`, `security.h`) and kernel audit types.
- Integration role: almost every decision point in `hooks.c` funnels through this API; `avc_policy_seqno()` also drives revalidation and task/file caches.
- Risks: audit behavior is subtle, especially `auditdeny` semantics in `avc_audit_required()`; callers using `*_noaudit` must explicitly audit if needed.
- Study notes: understand `struct av_decision` flow and how permissive/neveraudit flags affect both return codes and logging.

## `sources/bpf-next/security/selinux/include/avc_ss.h`
- Purpose: AVC-facing declarations for security-server reset and class/permission name mapping.
- Important symbols: `avc_ss_reset()`, `struct security_class_mapping`, `secclass_map[]`.
- Dependencies: basic types only; actual mapping data is supplied by `classmap.h`.
- Integration role: bridges policy/security-server concepts to the AVC and warning/audit paths; `hooks.c` uses `secclass_map` for netlink warning output.
- Risks: class map ordering must stay consistent with SELinux class numbering.
- Study notes: read together with `classmap.h`; this file is the declaration side.

## `sources/bpf-next/security/selinux/include/classmap.h`
- Purpose: defines the string mapping from SELinux object classes and permissions to their policy names.
- Important symbols: `COMMON_*_PERMS` macros and the global `secclass_map[]` array.
- Dependencies: capability and socket-family kernel enums; compile-time guards on `CAP_LAST_CAP` and `PF_MAX`.
- Integration role: canonical name table for policy parsing, diagnostics, unknown-message logging, and any class/perm stringification.
- Risks: tightly coupled to kernel enum growth and SELinux policy class definitions; the `#error` guards intentionally force updates when capabilities or address families expand.
- Study notes: new SELinux permissions/classes usually require synchronized updates here, in policy definitions, and often in switch statements inside `hooks.c`.

## `sources/bpf-next/security/selinux/include/conditional.h`
- Purpose: declarations for SELinux boolean/policy conditional management, mainly exported to selinuxfs-facing code.
- Important symbols: `security_get_bools()`, `security_set_bools()`, `security_get_bool_value()`.
- Dependencies: `security.h` and `struct selinux_policy`.
- Integration role: lightweight API surface for runtime boolean inspection and updates.
- Risks: none visible here beyond coupling to policy internals.
- Study notes: this header is purely declarative in this subset; behavior lives elsewhere.

## `sources/bpf-next/security/selinux/include/hash.h`
- Purpose: tiny inline hash helper for AVC-style keying, based on MurmurHash3 mixing.
- Important symbols: `av_hash(key1, key2, key3, mask)`.
- Dependencies: `u32` availability from inclusion context.
- Integration role: reusable low-level primitive for cache-table indexing.
- Risks: caller must supply an appropriate bitmask-sized table; quality depends on mask design rather than modulo arithmetic.
- Study notes: the function is compact enough to audit directly; it mixes exactly three 32-bit inputs.

## `sources/bpf-next/security/selinux/include/ibpkey.h`
- Purpose: public API for Infiniband PKEY SID lookup and cache flush.
- Important symbols: `sel_ib_pkey_flush()`, `sel_ib_pkey_sid()`.
- Dependencies: `flask.h` for `SECINITSID_UNLABELED`; gated by `CONFIG_SECURITY_INFINIBAND`.
- Integration role: gives callers a stable interface while compiling to stubs when Infiniband SELinux support is disabled.
- Risks: stub behavior silently returns `UNLABELED`, so callers must rely on Kconfig to know whether real policy lookup exists.
- Study notes: compare with other SELinux feature headers using the same real-impl vs inline-stub pattern.

## `sources/bpf-next/security/selinux/include/ima.h`
- Purpose: declaration wrapper for SELinux-to-IMA measurement helpers.
- Important symbols: `selinux_ima_measure_state()`, `selinux_ima_measure_state_locked()`.
- Dependencies: `security.h`; behavior gated by `CONFIG_IMA`.
- Integration role: exposes measurement hooks while compiling to no-ops when IMA is absent.
- Risks: no-op stubs mean callers can invoke unconditionally without feature checks, but measurement coverage disappears under config-off builds.
- Study notes: simple Kconfig facade; real behavior is all in `ima.c`.

## `sources/bpf-next/security/selinux/include/initcalls.h`
- Purpose: prototypes for SELinux subsystem init routines.
- Important symbols: `init_sel_fs()`, `sel_netport_init()`, `sel_netnode_init()`, `sel_netif_init()`, `sel_netlink_init()`, `sel_ib_pkey_init()`, `selinux_nf_ip_init()`, `selinux_initcall()`.
- Dependencies: none beyond normal C declarations.
- Integration role: centralizes init entry points for SELinux submodules and late registration pieces like netfilter.
- Risks: ordering matters but is not described here; actual sequencing must be studied in callers.
- Study notes: use this as the map of SELinux sub-initializers present in this subset.

## `sources/bpf-next/security/selinux/include/initial_sid_to_string.h`
- Purpose: static mapping from initial SID numeric slots to policy string names.
- Important symbols: `initial_sid_to_string[]`.
- Dependencies: `stddef.h` only.
- Integration role: lookup table for built-in initial SIDs such as `kernel`, `unlabeled`, `file`, `init`, `any_socket`, and `devnull`.
- Risks: sparse entries are deliberately `NULL`; callers must not assume every index has a printable name.
- Study notes: this table reflects fixed initial SID numbering and should stay synchronized with `flask` definitions.

## `sources/bpf-next/security/selinux/include/netif.h`
- Purpose: interface for the network-interface SID cache.
- Important symbols: `sel_netif_flush()`, `sel_netif_sid()`.
- Dependencies: network namespace type.
- Integration role: used by packet ingress/egress checks in `hooks.c` to translate interface indices into SELinux netif SIDs.
- Risks: cache semantics are opaque here; policy reset must flush it, which `hooks.c` does via AVC callback.
- Study notes: pair with packet paths like `selinux_inet_sys_rcv_skb()` and `selinux_ip_postroute()`.

## `sources/bpf-next/security/selinux/include/netlabel.h`
- Purpose: SELinux wrapper API around the NetLabel subsystem.
- Important symbols: socket/packet helpers such as `selinux_netlbl_skbuff_getsid()`, `selinux_netlbl_skbuff_setsid()`, `selinux_netlbl_socket_post_create()`, `selinux_netlbl_socket_connect()`, plus reset/free/error helpers.
- Dependencies: sockets, sk_buffs, request sockets, SCTP, AVC audit data, and `objsec.h` socket security blobs.
- Integration role: packet and socket labeling path used throughout `hooks.c` for peer SID resolution, connection labeling, and outbound labeling.
- Risks: extensive Kconfig stubbing under `CONFIG_NETLABEL` means call sites must work correctly with either real labels or `SECSID_NULL`/no-op behavior.
- Study notes: the stubs document expected fallback semantics clearly; they are worth reading before the full implementation.

## `sources/bpf-next/security/selinux/include/netnode.h`
- Purpose: interface for node-address-to-SID lookup/cache.
- Important symbols: `sel_netnode_flush()`, `sel_netnode_sid()`.
- Dependencies: only basic types.
- Integration role: used in bind/connect/packet routing checks to translate IPv4/IPv6 addresses into SELinux node labels.
- Risks: none visible here beyond dependence on policy-reset flushing.
- Study notes: follow calls from `selinux_socket_bind()`, `selinux_inet_sys_rcv_skb()`, and `selinux_ip_postroute()`.

## `sources/bpf-next/security/selinux/include/netport.h`
- Purpose: interface for protocol/port-to-SID lookup/cache.
- Important symbols: `sel_netport_flush()`, `sel_netport_sid()`.
- Dependencies: basic integer types.
- Integration role: used for `name_bind`/`name_connect` checks in socket paths.
- Risks: behavior for ephemeral vs privileged ports is decided by callers, not this API.
- Study notes: see `selinux_socket_bind()` and `selinux_socket_connect_helper()` for the policy points that consume it.

## `sources/bpf-next/security/selinux/include/objsec.h`
- Purpose: defines all SELinux per-object security blobs plus inline accessors to reach them through LSM blob storage.
- Important symbols: `cred_security_struct`, `task_security_struct`, `inode_security_struct`, `file_security_struct`, `superblock_security_struct`, `sk_security_struct`, `bpf_security_struct`, `perf_event_security_struct`, `pkey_security_struct`, and accessors like `selinux_cred()`, `selinux_inode()`, `selinux_sock()`, `current_sid()`.
- Dependencies: kernel object types, `flask.h`, `avc.h`, BPF and networking types, and `selinux_blob_sizes`.
- Integration role: foundational ABI between hook code and the LSM blob allocator; all label state lives in these structs.
- Risks: blob offsets come from `selinux_blob_sizes`, so size/order mismatches are catastrophic; concurrency expectations are per-struct and mixed (some fields are lockless, some spinlock-protected).
- Study notes: start here when decoding any `selinux_*()` accessor call in `hooks.c`; the small task-side AVC directory cache is also defined here.

## `sources/bpf-next/security/selinux/include/policycap.h`
- Purpose: enumerates SELinux policy capabilities known to this kernel build.
- Important symbols: `POLICYDB_CAP_*` enum, `__POLICYDB_CAP_MAX`, `POLICYDB_CAP_MAX`, `selinux_policycap_names`.
- Dependencies: none beyond shared headers.
- Integration role: runtime feature switches referenced heavily in `hooks.c` (`netpeer`, `openperm`, `extsockclass`, `memfd_class`, `bpf_token_perms`, etc.).
- Risks: enum ordering must match the names array and policy storage layout.
- Study notes: many seemingly hardcoded behavior branches in `hooks.c` are actually policycap-gated; keep this list nearby when reading those paths.

## `sources/bpf-next/security/selinux/include/policycap_names.h`
- Purpose: defines the printable/policy-facing names for each policy capability enum slot.
- Important symbols: `selinux_policycap_names[__POLICYDB_CAP_MAX]`.
- Dependencies: `policycap.h`.
- Integration role: used by state reporting and likely policy parsing/display; `ima.c` serializes these names into measured SELinux state.
- Risks: must remain index-aligned with `policycap.h`; any new capability needs updates in both files.
- Study notes: this is the user-visible vocabulary for capability toggles, not just internal labels.
