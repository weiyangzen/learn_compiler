## `sources/bpf-next/security/apparmor/apparmorfs.c`
Purpose: implements AppArmor’s userspace filesystem surface, split between `securityfs` static entries and an internal `apparmorfs` policy/introspection tree mounted behind the `policy` magic symlink.

Important symbols/configuration: `aafs_create/remove` manage dynamic dentries with `aa_common_ref` refcount plumbing; `.load/.replace/.remove` route to `policy_update`; `.access` implements transactional query commands (`label`, `labelall`, `profile`, `data`); `CONFIG_SECURITY_APPARMOR_EXPORT_BINARY` enables raw policy export, zstd decompression, raw-data dentries, and symlink generation.

Dependencies/integration: heavily couples to namespaces, labels, profiles, loaddata, policy unpacking, audit/permission checks, `securityfs`, VFS helpers, wait queues, and zstd. It is the main bridge between policy objects in memory and admin/inspection tooling in userspace.

Risks: dense lifetime/locking code across dentries/inodes/namespaces (`i_private`, `aa_common_ref`, nested namespace locks); user-controlled query buffers are parsed in-place and depend on strict NUL framing; raw-data export paths rely on runtime capability checks and decompression correctness; namespace traversal and dynamic tree updates are race-sensitive.

Study notes: trace `aa_create_aafs()` first, then `__aafs_ns_mkdir()` and `__aafs_profile_mkdir()` for tree shape; `query_label/query_data` show the ABI for `.access`; `ns_revision_*` is the revision-notify interface; raw-data handling is optional and materially changes the filesystem ABI.

## `sources/bpf-next/security/apparmor/audit.c`
Purpose: central AppArmor audit formatting and dispatch, plus audit-rule integration with the kernel audit subsystem.

Important symbols/configuration: `audit_mode_names`, `aa_audit_type`, and `aa_class_names` define externally visible audit strings; `audit_pre()` emits common fields; `aa_audit()` maps `AUDIT_APPARMOR_AUTO` through profile modes (`complain`, `quiet`, `kill`) and may signal tasks on denial.

Dependencies/integration: depends on profile mode macros, label formatting, root namespace naming, `common_lsm_audit()`, and task signaling. Audit rule helpers parse AppArmor labels via `aa_label_parse()` and match with `aa_label_is_subset()`.

Risks: audit behavior is mode-dependent and can suppress logs (`AUDIT_QUIET*`) or convert denials to kills; audit-rule matching assumes rules are rooted in `root_ns`, so namespace semantics matter.

Study notes: read `aa_audit()` alongside `include/audit.h` and `policy.h` mode macros; the rule path is limited to `AUDIT_SUBJ_ROLE`.

## `sources/bpf-next/security/apparmor/capability.c`
Purpose: mediates Linux capability use against AppArmor policy, including audit caching and legacy/new policy encodings.

Important symbols/configuration: `aa_sfs_entry_caps[]` publishes capability feature flags; `profile_capable()` prefers DFA-based policy mediation when `AA_CLASS_CAP` is present, otherwise falls back to bitmap rules; `audit_caps()` deduplicates repeated capability audit events per CPU for 1 second.

Dependencies/integration: uses `capability_names.h`, profile rulesets, `aa_check_perms()`, `aa_audit()`, and task creds. `aa_capable()` is the label-wide entry point; `aa_profile_capget()` projects policy into a `kernel_cap_t`.

Risks: per-CPU audit cache stores credential refs and timeouts, so correctness depends on careful CPU-local handling; mixed legacy/extended mediation paths complicate reasoning; `aa_profile_capget()`’s bit-packing loop is worth close review because it reconstructs caps from 32-bit chunks.

Study notes: compare the DFA path in `profile_capable()` to the older `rules->caps.*` path; `CAP_OPT_NOAUDIT` only suppresses/annotates auditing, not permission evaluation.

## `sources/bpf-next/security/apparmor/crypto.c`
Purpose: provides SHA-256 hashing for loaded policy blobs and profiles.

Important symbols/configuration: `aa_hash_size()` returns `SHA256_DIGEST_SIZE`; `aa_calc_hash()` hashes arbitrary buffers; `aa_calc_profile_hash()` prepends the little-endian ABI version before hashing policy payload; all behavior is gated by `aa_g_hash_policy` and `CONFIG_SECURITY_APPARMOR_HASH`.

Dependencies/integration: used by policy load/export code and filesystem hash display paths.

Risks: callers own returned heap buffers; hash generation silently no-ops when hashing is disabled, so consumers must tolerate missing hashes.

Study notes: the profile hash covers version plus raw policy bytes, not just parsed rule state.

## `sources/bpf-next/security/apparmor/domain.c`
Purpose: handles profile attachment, exec-time domain transitions, `change_hat`, `change_profile`, and `onexec` semantics.

Important symbols/configuration: `find_attach()` selects best unconfined attachment by path specificity and xattr matches; `x_table_lookup()` and `x_to_label()` resolve transition table indices and fallbacks (`ix`, `ux`, stacking); `apparmor_bprm_creds_for_exec()` is the main exec hook; `aa_change_hat()` and `aa_change_profile()` implement self-directed transitions.

Dependencies/integration: depends on file/path matching, xattr lookup, label construction macros, namespace visibility, ptrace mediation, no-new-privs tracking in `aa_task_ctx`, and audit helpers.

Risks: this is one of the most subtle files: transition resolution combines DFA results, namespace visibility, stacking, fallback modes, learning/null profiles, and ptrace/nnp restrictions; `next_name()` is a stub returning `NULL`, so table-driven multi-name iteration is either incomplete here or intentionally deferred elsewhere.

Study notes: follow the exec path in order: `apparmor_bprm_creds_for_exec()` -> `handle_onexec()` or `profile_transition()` -> `x_to_label()`/`find_attach()`; `change_profile_perms()` and the label-building macros in `lib.h` are central to compound-label behavior.

## `sources/bpf-next/security/apparmor/file.c`
Purpose: mediates filesystem path access, link operations, open-file revalidation, and inherited file cleanup.

Important symbols/configuration: `aa_audit_file()` is the common file audit path; `aa_lookup_condperms()` and `aa_str_perms()` map DFA states to conditional permissions; `aa_path_perm()` checks pathname-based access; `aa_file_perm()` revalidates already-open files against cached `aa_file_ctx`; `aa_inherit_files()` replaces unauthorized inherited FDs with `aa_null`.

Dependencies/integration: ties together labels, profiles, path rendering, DFA-based file policy, unix-socket special cases, file security blobs, and the `.null` device built by `apparmorfs.c`.

Risks: correctness depends on cache invalidation and subset checks (`__aa_subj_label_is_cached`, unix peer revalidation); link mediation is pairwise and stateful; deleted/delegated paths and socket-backed files take special branches.

Study notes: separate the pathname path (`aa_path_perm`) from the open-file revalidation path (`aa_file_perm`); `profile_path_link()` shows the paired-DFA encoding for hardlink mediation.

## `sources/bpf-next/security/apparmor/include/af_unix.h`
Purpose: declarations and helpers for fine-grained AF_UNIX mediation.

Important symbols/configuration: address-shape macros (`is_unix_addr_anon`, `is_unix_addr_fs`, `is_unix_connected`) and prototypes for bind/connect/accept/msg/file permission checks.

Dependencies/integration: consumed by file/socket mediation code and AF_UNIX-specific implementation files not shown here.

Risks: the header guard is incomplete in the visible snippet because `#define __AA_AF_UNIX_H` is missing after `#ifndef`, which would allow multiple inclusion if the file is truly as shown.

Study notes: this header is interface-only; real semantics come from the AF_UNIX implementation and `net.h` peer-label state.

## `sources/bpf-next/security/apparmor/include/apparmor.h`
Purpose: global AppArmor class IDs and runtime tunables.

Important symbols/configuration: mediation class constants (`AA_CLASS_*`), exported module flags like `aa_g_audit`, `aa_g_hash_policy`, `aa_g_export_binary`, and compression-level macros that collapse to zstd helpers only when binary export is enabled.

Dependencies/integration: nearly every source file uses class IDs or global flags from here.

Risks: class IDs define ABI-facing behavior for DFA dispatch and audit output; `AA_CLASS_LAST` must stay consistent with label mediation bitmasks.

Study notes: `AA_MIN_CLEVEL/AA_MAX_CLEVEL` become zero when binary export is off, which directly affects filesystem feature reporting.

## `sources/bpf-next/security/apparmor/include/apparmorfs.h`
Purpose: public definitions for the AppArmor filesystem layers.

Important symbols/configuration: `aa_sfs_entry` describes static `securityfs` nodes; `AA_SFS_FILE_*` and `AA_SFS_DIR` macros build feature trees; enum indexes define `ns->dents[]`, `profile->dents[]`, and raw-data layout.

Dependencies/integration: used by `apparmorfs.c` and by feature tables in other modules such as capabilities/resources/network.

Risks: the dent-array index enums are structural ABI for internal tree construction; changes must stay synchronized with users in `policy.h`, `policy_ns.h`, and raw-data code.

Study notes: the macros make the static feature tree declarative; dynamic policy-tree nodes use the dent index macros like `ns_subload()` and `prof_dir()`.

## `sources/bpf-next/security/apparmor/include/audit.h`
Purpose: AppArmor audit API, event schema, operation-name constants, and mode/type enums.

Important symbols/configuration: `enum audit_mode`, `enum audit_type`, `DEFINE_AUDIT_DATA`, and the large `struct apparmor_audit_data` union that carries per-subsystem fields.

Dependencies/integration: all mediators populate this structure before calling `aa_audit()`/`aa_audit_msg()`.

Risks: the union-heavy payload means field interpretation depends on `common.type`/operation discipline; mode handling (`complain_error`, `AUDIT_NOQUIET`, `AUDIT_ALL`) is spread between callers and `aa_audit()`.

Study notes: the operation string constants are the canonical audit op names across the subsystem.

## `sources/bpf-next/security/apparmor/include/capability.h`
Purpose: capability mediation types and external entry points.

Important symbols/configuration: `struct aa_caps` holds allow/audit/deny/quiet/kill/extended masks; `aa_sfs_entry_caps[]` is exported for the feature tree; `aa_capable()` and `aa_profile_capget()` are the main APIs.

Dependencies/integration: included by policy structures and capability mediation code.

Risks: comments and field names reflect both legacy and extended mediation, so callers must know which path produced a decision.

Study notes: `aa_free_cap_rules()` is currently a no-op, implying capability state is embedded or freed elsewhere.

## `sources/bpf-next/security/apparmor/include/cred.h`
Purpose: helpers for storing and retrieving AppArmor labels from credential security blobs, including “newest label” and critical-section helpers.

Important symbols/configuration: `cred_label()`, `set_cred_label()`, `aa_get_current_label()`, `begin_current_label_crit_section()`, and namespace helper `aa_get_current_ns()`.

Dependencies/integration: used everywhere AppArmor reads current/task creds or needs to tolerate stale labels.

Risks: critical-section variants have explicit rules about cred mutation and sleeping; using the wrong helper under locks or across cred replacement would be unsafe.

Study notes: the stale-label repair path may replace the current task’s cred label on demand, which is a key design point for live policy replacement.

## `sources/bpf-next/security/apparmor/include/crypto.h`
Purpose: public hashing API with config-dependent stubs.

Important symbols/configuration: when `CONFIG_SECURITY_APPARMOR_HASH` is disabled, hash helpers inline to no-op/zero-return stubs.

Dependencies/integration: consumers can call hash helpers unconditionally and rely on compile-time stubbing.

Risks: callers must not assume returned hashes are non-NULL unless hashing is enabled.

Study notes: this header cleanly isolates optional hashing support from the rest of the subsystem.

## `sources/bpf-next/security/apparmor/include/domain.h`
Purpose: public interface for exec transitions and user-driven domain changes.

Important symbols/configuration: flag bits `AA_CHANGE_TEST`, `AA_CHANGE_ONEXEC`, `AA_CHANGE_STACK`; prototypes for `apparmor_bprm_creds_for_exec()`, `aa_change_hat()`, `aa_change_profile()`, and `x_table_lookup()`.

Dependencies/integration: consumed by procattr/task control paths and policy enforcement hooks.

Risks: the flag combinations are semantically significant, especially `ONEXEC` plus `STACK`.

Study notes: small header, but it exposes the main transition ABI inside the subsystem.

## `sources/bpf-next/security/apparmor/include/file.h`
Purpose: public file-mediation API, permission constants for exec transitions, and file context definition.

Important symbols/configuration: `struct aa_file_ctx` caches file label plus granted mask; `AA_X_*` bits encode transition-table indices/types/fallback flags; `aa_map_file_to_perms()` maps `struct file` open state to AppArmor perms.

Dependencies/integration: used by path/file mediators, domain transition code, and policy parsing.

Risks: `xindex` encoding is compact and overloaded; consumers must interpret table index, type, and flags consistently.

Study notes: this header is the bridge between generic file permissions and the special exec-transition encoding.

## `sources/bpf-next/security/apparmor/include/ipc.h`
Purpose: minimal IPC mediation API for signals.

Important symbols/configuration: exports `aa_may_signal()` plus signal mapping bounds `SIGUNKNOWN` and `MAXMAPPED_SIG`.

Dependencies/integration: used by domain/ptrace/task paths that need signal mediation.

Risks: duplicated signal constants also appear in `signal.h`; consistency matters.

Study notes: the actual signal mediation logic lives in `ipc.c`.

## `sources/bpf-next/security/apparmor/include/label.h`
Purpose: core label/proxy/set data structures, iteration macros, refcounting helpers, merge/build helpers, and label parsing/printing APIs.

Important symbols/configuration: `struct aa_label`, `struct aa_proxy`, `struct aa_labelset`; traversal macros like `label_for_each*` and `fn_for_each*`; newest/stale/refcount helpers; formatting/parsing APIs; subset/merge operations.

Dependencies/integration: foundational to nearly every AppArmor subsystem: files, domains, audit, namespaces, sockets, policy replacement.

Risks: heavy macro abstraction hides control flow and error propagation; stale-label indirection through proxies is subtle; many helpers assume lock or RCU context discipline.

Study notes: understand `FLAG_STALE`, `proxy->label`, `aa_get_newest_label()`, and the `fn_label_build*` macros before reading higher-level transition code.

## `sources/bpf-next/security/apparmor/include/lib.h`
Purpose: common utilities, debug/assert infrastructure, shared policy/name helpers, and label-building macros.

Important symbols/configuration: `AA_DEBUG`, `AA_BUG`, `AA_ERROR`; `aa_common_ref`/`enum reftype`; path mediation helper `path_mediated_fs()`; shared `aa_policy` structure; `fn_label_build()` and `fn_label_build_in_scope()` macros.

Dependencies/integration: used across filesystem, policy, label, and transition code.

Risks: the label-build macros are powerful but opaque; they allocate vectors, merge profiles, and propagate `ERR_PTR`/`NULL` differently.

Study notes: `aa_common_ref` is the type-erased refcount object stored in `inode->i_private` by apparmorfs.

## `sources/bpf-next/security/apparmor/include/match.h`
Purpose: DFA matcher definitions for AppArmor’s packed policy automata.

Important symbols/configuration: `struct aa_dfa`, table headers, table access macros, accept-flag helpers, matching entry points (`aa_dfa_match*`, `aa_dfa_leftmatch`, `aa_dfa_outofband_transition`), and on-disk/header constants like `YYTH_MAGIC`.

Dependencies/integration: file, capability, signal, label, and domain mediation all rely on these DFA operations.

Risks: table format is compact and endian-sensitive; accept-table flag semantics directly influence permission lookup, owner conditionals, and out-of-band transitions.

Study notes: out-of-band and NUL transitions are essential for paired rules and xattr/transition encodings.

## `sources/bpf-next/security/apparmor/include/mount.h`
Purpose: public API for mount-related mediation.

Important symbols/configuration: mount permission bits (`AA_MAY_PIVOTROOT`, `AA_MAY_MOUNT`, `AA_MAY_UMOUNT`) and prototypes for remount/bind/move/new mount, umount, and pivot-root checks.

Dependencies/integration: consumed by LSM mount hooks and policy code.

Risks: `AA_AUDIT_DATA` and `AA_MNT_CONT_MATCH` share the same bit value in this header, so callers must interpret them contextually.

Study notes: implementation is not shown here, only the ABI surface.

## `sources/bpf-next/security/apparmor/include/net.h`
Purpose: network mediation API, network permission constants, socket security context, and audit helpers.

Important symbols/configuration: `AA_MAY_SEND/RECEIVE/...`, `struct aa_sk_ctx` carrying subject/peer labels, `DEFINE_AUDIT_NET`/`DEFINE_AUDIT_SK`, and entry points for AF-level, socket-level, file-backed socket, and secmark checks.

Dependencies/integration: used by generic net mediation and AF_UNIX-specific logic; file revalidation in `file.c` reaches `aa_sock_file_perm()` via this interface.

Risks: peer caching uses RCU pointers plus `peer_lastupdate` pointer comparison, so stale-peer handling is subtle.

Study notes: distinguish FS-like socket perms (`NET_FS_PERMS`) from peer mediation (`NET_PEER_MASK`).

## `sources/bpf-next/security/apparmor/include/path.h`
Purpose: path rendering API and path-flag definitions used during mediation.

Important symbols/configuration: `enum path_flags` controls disconnected/deleted/chroot behavior; `aa_path_name()` returns a mediated pathname into a shared buffer; `aa_get_buffer()`/`aa_put_buffer()` manage temporary path buffers.

Dependencies/integration: core dependency of file and exec-transition mediation.

Risks: many decisions hinge on path rendering flags, especially deleted/disconnected-path handling.

Study notes: callers frequently combine profile-specific `path_flags` with per-operation flags.

## `sources/bpf-next/security/apparmor/include/perms.h`
Purpose: canonical permission-bit definitions, `struct aa_perms`, accumulation helpers, and permission/audit APIs.

Important symbols/configuration: file/domain/network-related `AA_MAY_*` bits; `AA_X_*`-adjacent exec bits live elsewhere but combine with these; `aa_perms_accum()` vs `aa_perms_accum_raw()` differ materially; `aa_check_perms()` is the central evaluator after DFA lookup.

Dependencies/integration: every mediator builds or consumes `aa_perms`.

Risks: overlapping bit reuse (`AA_LINK_SUBSET` overlays `AA_MAY_LOCK`) and accumulation semantics are easy to misread; allow/deny/audit/quiet/kill fields are intentionally not independent.

Study notes: `allperms`/`nullperms` are important sentinels in multi-profile aggregation.

## `sources/bpf-next/security/apparmor/include/policy.h`
Purpose: main policy/profile/ruleset data model and policy-management API.

Important symbols/configuration: `struct aa_policydb`, `struct aa_ruleset`, `struct aa_attachment`, `struct aa_profile`; profile mode macros; policy-management entry points like `aa_replace_profiles()` and `aa_remove_profiles()`; mediation helpers `RULE_MEDIATES*`.

Dependencies/integration: this is the central type hub for mediation, filesystem exposure, loading/unpacking, and label composition.

Risks: profiles embed variable-length labels/rule vectors; many helpers rely on profile staleness/newest semantics; attachment and DFA structures encode much of the execution behavior indirectly.

Study notes: `profile_unconfined()` means mode-based unconfined, distinct from broader label/subset concepts.

## `sources/bpf-next/security/apparmor/include/policy_compat.h`
Purpose: version/ABI compatibility helpers for older packed policy formats.

Important symbols/configuration: version constants `v5`..`v9`, ABI flag masks, and conversion entry points for xmatch/policy/file compatibility mapping.

Dependencies/integration: used during policy unpack/load before mediation structures are consumed.

Risks: compatibility mapping changes semantics of loaded policy, so ABI versioning directly affects runtime behavior.

Study notes: `v9` is called out as the point where xbits become permission bits in the policydb.

## `sources/bpf-next/security/apparmor/include/policy_ns.h`
Purpose: namespace data model and namespace-management API.

Important symbols/configuration: `struct aa_ns` holds profile tree, labelset, revision/waitqueue, rawdata list, dentries, and accounting; helpers expose namespace visibility/naming and refcounting via the unconfined profile.

Dependencies/integration: apparmorfs, label visibility, attachment lookup, and policy replacement all pivot around namespaces.

Risks: namespace refs are implicit through `unconfined`; lock ordering across parent/child namespaces matters and is visible in filesystem code.

Study notes: namespace visibility is hierarchical; `revision` is both notification state and part of raw-data naming.

## `sources/bpf-next/security/apparmor/include/policy_unpack.h`
Purpose: packed-policy loading/unpacking API and raw-load-data lifetime model.

Important symbols/configuration: `struct aa_loaddata` holds raw/compressed payload, revision, ABI, hash, dentries, and dual refcounts (`count` for fs/inode users, `pcount` for profiles); `struct aa_ext` is the unpack cursor; raw-data dent index enum defines export tree layout.

Dependencies/integration: consumed by load/replace/remove paths and raw-data apparmorfs export.

Risks: dual refcount model is subtle; comments explicitly state list membership is not a refcount, so callers must hold `ns->lock` while walking `rawdata_list`.

Study notes: raw payload may be stored compressed or uncompressed; export code decides whether decompression is needed.

## `sources/bpf-next/security/apparmor/include/procattr.h`
Purpose: `/proc/<pid>/attr` interface declarations.

Important symbols/configuration: `aa_getprocattr()` and `aa_setprocattr_changehat()`.

Dependencies/integration: ties userland procattr writes/reads to label formatting and hat transitions.

Risks: no implementation shown here, so semantics must be checked elsewhere before drawing conclusions.

Study notes: `changehat` has a dedicated procattr setter entry point.

## `sources/bpf-next/security/apparmor/include/resource.h`
Purpose: rlimit mediation data structures and APIs.

Important symbols/configuration: `struct aa_rlimit`, exported `aa_sfs_entry_rlimit[]`, `aa_task_setrlimit()`, and transition helper `__aa_transition_rlimits()`.

Dependencies/integration: rulesets embed `aa_rlimit`; feature tree exposes rlimit capability support.

Risks: only selected hard limits in `mask` are enforced, so unset entries are intentionally ignored.

Study notes: free helper is a no-op, indicating straightforward ownership.

## `sources/bpf-next/security/apparmor/include/secid.h`
Purpose: secid/secctx translation API for AppArmor labels.

Important symbols/configuration: reserved secid values `AA_SECID_INVALID` and `AA_SECID_WILDCARD`; conversion/allocation/free prototypes.

Dependencies/integration: used by LSM secctx plumbing and auditing/label export paths.

Risks: secid display behavior depends on external sysctl `apparmor_display_secid_mode`.

Study notes: no implementation shown; this is pure interface surface.

## `sources/bpf-next/security/apparmor/include/sig_names.h`
Purpose: static mapping tables from Linux signal numbers to AppArmor’s mediated signal IDs and printable names.

Important symbols/configuration: `sig_map[]` handles aliases and arch-dependent signals; `sig_names[]` is indexed by the mapped internal value and includes a final `"exists"` sentinel.

Dependencies/integration: used by `ipc.c` audit formatting and signal-number normalization.

Risks: arch-conditional entries can change table population; callers must handle `SIGUNKNOWN` and realtime signals separately.

Study notes: AppArmor signal mediation uses its own compact namespace, not raw Linux signal numbers.

## `sources/bpf-next/security/apparmor/include/signal.h`
Purpose: shared signal mediation constants.

Important symbols/configuration: `SIGUNKNOWN`, `MAXMAPPED_SIG`, `MAXMAPPED_SIGNAME`, and `SIGRT_BASE`.

Dependencies/integration: consumed by signal mapping/audit code and by `sig_names.h`.

Risks: duplicated `SIGUNKNOWN`/`MAXMAPPED_SIG` definitions also exist in `ipc.h`; they must stay aligned.

Study notes: realtime signals are represented as `SIGRT_BASE + offset`.

## `sources/bpf-next/security/apparmor/include/task.h`
Purpose: task-context storage and task-related mediation declarations.

Important symbols/configuration: `struct aa_task_ctx` stores `nnp`, `onexec`, `previous`, and `token`; helper APIs manage current-label replacement and hat/onexec transitions; ptrace/signal/userns permission constants live here.

Dependencies/integration: domain transitions, no-new-privs tracking, ptrace checks, and task security blobs all depend on this header.

Risks: transition state in `aa_task_ctx` must be cleared or duplicated correctly across exec/fork; token mismatches can trigger kill behavior higher up.

Study notes: `aa_clear_task_ctx_trans()` explains the lifecycle of deferred transition state.

## `sources/bpf-next/security/apparmor/ipc.c`
Purpose: signal IPC mediation and auditing between labels.

Important symbols/configuration: `map_signal_num()` normalizes kernel signals into AppArmor’s internal namespace; `audit_signal_cb()` formats signal audits; `profile_signal_perm()` evaluates signal policy via `AA_CLASS_SIGNAL`; `aa_may_signal()` cross-checks sender write permission and target read permission.

Dependencies/integration: uses signal name tables, label matching, `aa_check_perms()`, and the `xcheck_labels` macro to enforce bilateral policy.

Risks: bilateral mediation means success requires both perspectives to allow the operation; realtime and unmapped signal handling must stay consistent with the static tables.

Study notes: signal mediation is label-to-label, not path-based, and uses DFA label matching rather than simple bitmaps.
