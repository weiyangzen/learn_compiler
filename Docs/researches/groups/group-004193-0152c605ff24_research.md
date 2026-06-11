## `sources/bpf-next/security/apparmor/label.c`
- Purpose: core `aa_label` lifecycle and algorithms for AppArmor’s compound-label model. It owns proxy indirection, reference counting, labelset RB-tree membership, merge/subset operations, string formatting, parsing, and stale-label refresh.
- Important symbols: `aa_alloc_proxy`, `__aa_proxy_redirect`, `aa_vec_unique`, `aa_label_alloc`, `aa_label_insert`, `aa_label_merge`, `aa_label_match`, `aa_label_strn_parse`, `aa_label_snxprint`, `aa_update_label_name`, `__aa_labelset_update_subtree`.
- Data/ordering model: labels are sorted canonical vectors of `aa_profile *`; `profile_cmp`/`vec_cmp` define tree/set ordering across namespace level and hierarchical names. Compound labels live in `aa_labelset.root` RB trees guarded by `ls->lock`.
- Dependencies: heavy coupling to namespace/profile code (`labels_ns`, `aa_get_newest_profile`, `aa_label_remove`, `ns_unconfined`), DFA matching (`aa_dfa_match*`, `aa_lookup_perms`), secid allocation, audit/seq output, and text parsing helpers from `lib.c`/policy lookup.
- Integration role: this is the identity layer used by tasks, files, sockets, secids, and policy transitions. Other subsystems rely on stable label equality, replacement redirection via proxies, and string serialization/parsing for procfs/audit/socket peer contexts.
- Risks: dense RCU/refcount interplay; stale label replacement must preserve proxy semantics; tree replacement assumes ordering equivalence; parse/merge paths can collapse to a single profile after dedup; lock discipline is strict (`ns->lock`, labelset rwlock, RCU callbacks).
- Study notes: follow the lifecycle `alloc/init -> insert/find/merge -> stale redirect -> destroy/free`; pay attention to `proxy` as the stable identity handle, distinct from replaceable `label`; the permission match path first tries whole-compound DFA matching, then component-wise accumulation.

## `sources/bpf-next/security/apparmor/lib.c`
- Purpose: shared utility layer for debug/audit parameter parsing, string-table management, counted strings, permission-string rendering, generic permission auditing, and base policy object initialization.
- Important symbols: `aa_parse_debug_params`, `aa_print_debug_params`, `aa_resize_str_table`, `skipn_spaces`, `aa_splitn_fqname`, `aa_str_alloc`, `aa_perm_mask_to_str`, `aa_audit_perm_mask`, `aa_apply_modes_to_perms`, `aa_check_perms`, `aa_policy_init`.
- Configuration surface: `debug_values_table` maps sysfs/module parameter tokens to internal debug bitmasks; `nullperms` and `allperms` are global baseline permission structs used across the module.
- Dependencies: audit infrastructure, permission structures (`aa_perms`), policy/profile mode macros, and label matching via `aa_label_match`.
- Integration role: many files depend on this for parsing `:ns:profile` syntax, allocating counted strings used by labels/policies, and converting raw computed permissions into final allow/deny/audit results.
- Risks: `aa_check_perms` encodes subtle semantics for complain/kill/hide/quiet behavior; callers must apply mode modifiers before invoking it. `aa_splitn_fqname` tolerates namespace-only strings, which affects label/profile parsing.
- Study notes: treat `aa_apply_modes_to_perms` + `aa_check_perms` as the common “final authorization gate”; the counted-string API is part of AppArmor’s shared memory ownership pattern.

## `sources/bpf-next/security/apparmor/lsm.c`
- Purpose: AppArmor’s Linux Security Module entrypoint. Registers hook table, owns module parameters/sysctls, buffer pool management, DFA bootstrap, root namespace init, and the main hook implementations for creds, files, mounts, ptrace, sockets, procattrs, signals, userns, and optional io_uring/secmark paths.
- Important symbols: `apparmor_hooks`, `apparmor_blob_sizes`, `DEFINE_LSM(apparmor)`, `common_perm*` helpers, `apparmor_file_open`, `apparmor_socket_*`, `apparmor_get/setprocattr`, `aa_get_buffer`/`aa_put_buffer`, `aa_setup_dfa_engine`, `apparmor_init`.
- Configuration: module params `mode`, `hash_policy`, `export_binary`, `rawdata_compression_level`, `debug`, `audit`, `audit_header`, `lock_policy`, `logsyscall`, `path_max`, `paranoid_load`, `enabled`; many setters gate reads/writes on `apparmor_enabled`, `apparmor_initialized`, and policy admin/view capability.
- Dependencies: virtually every AppArmor subsystem. File/path checks call into `aa_path_perm`/`aa_file_perm`; mounts into `mount.c`; networking into `net.c`/`af_unix`; labels/profiles/namespaces for current-object identities; `nulldfa.in` and `stacksplitdfa.in` bootstrap policy DFAs.
- Integration role: converts kernel hook events into AppArmor permission checks, wires AppArmor into LSM infrastructure, and exposes runtime controls via sysfs/sysctl/module params.
- Risks: large concurrency surface across RCU, percpu caches, spinlocks, and hook contexts that may be atomic; parameter setters enforce nuanced privilege checks; socket peer labeling and Unix-domain cross-linking are stateful and easy to regress; buffer pool heuristics intentionally trade exact accounting for low contention.
- Study notes: start with `apparmor_hooks` to map hook to subsystem. Then read `common_perm*`, file hooks, socket hooks, and init path. `aa_get_buffer`/`aa_put_buffer` are important shared infrastructure for pathname mediation.

## `sources/bpf-next/security/apparmor/match.c`
- Purpose: DFA unpacking, verification, traversal, and left-match support for AppArmor’s serialized automata format.
- Important symbols: `aa_dfa_unpack`, `verify_table_headers`, `verify_dfa`, `aa_dfa_match`, `aa_dfa_match_len`, `aa_dfa_next`, `aa_dfa_match_until`, `aa_dfa_matchn_until`, `aa_dfa_leftmatch`.
- Binary/tooling relevance: consumes serialized DFA blobs with `table_set_header`/`table_header` records, validates magic/flags/table types, remaps 16-bit tables to 32-bit internal form, and supports optional equivalence classes plus diff-encoded/OOB transitions.
- Dependencies: low-level layout/macros from `include/match.h` plus generic helpers from `lib.h`; callers include policy loading, mount/network/file rule matching, and bootstrapped embedded DFAs.
- Integration role: this is the execution engine under most rule mediation. Other files assume DFA states index permission tables or accept metadata prepared during policy load/compat conversion.
- Risks: format validation is critical; malformed tables can otherwise create out-of-bounds transitions or diff-encoding loops. The unpacker mixes `kzalloc`/`kvzalloc`/`kvfree`, so ownership boundaries matter.
- Study notes: separate the pipeline into `unpack -> verify headers -> optional verify states -> runtime match`. The `match_char` macro is the central transition primitive used by all runtime traversals.

## `sources/bpf-next/security/apparmor/mount.c`
- Purpose: mount/umount/pivot_root mediation and auditing, using DFA-backed mount rules over mountpoint path, source path/string, fs type, flags, and optional mount data.
- Important symbols: `audit_mount`, `match_mnt_flags`, `do_match_mnt`, `aa_remount`, `aa_bind_mount`, `aa_move_mount`, `aa_new_mount`, `aa_umount`, `aa_pivotroot`.
- Dependencies: path name generation from `path.c`, generic label/profile iteration macros, DFA matching from `match.c`, permission lookup/audit helpers, filesystem flag inspection (`FS_BINARY_MOUNTDATA`, `FS_REQUIRES_DEV`).
- Integration role: called from `lsm.c` superblock/mount hooks to translate VFS mount operations into AppArmor mount-class permission checks.
- Risks: rule matching order is significant and encoded in DFA structure; binary mount data bypasses text continuation matching; bind/move/new mount paths allocate multiple shared buffers and rely on correct cleanup; pivot_root can trigger label replacement via `aa_replace_current_label`.
- Study notes: `do_match_mnt` shows the exact rule input sequence. Audit strings in `mnt_info_table` are useful for understanding failure stages.

## `sources/bpf-next/security/apparmor/net.c`
- Purpose: generic network mediation and audit formatting for non-filesystem sockets plus secmark checks; Unix-domain specifics are delegated to `af_unix`.
- Important symbols: `aa_sfs_entry_network*`, `audit_net_cb`, `aa_do_perms`, `aa_match_to_prot`, `aa_profile_af_perm`, `aa_af_perm`, `aa_sk_perm`, `aa_sock_file_perm`, `apparmor_secmark_check`.
- Permission model: matches `(address family, socket type, protocol)` through DFA states, supports early permission resolution via `AA_CONT_MATCH`, and applies final mode/audit behavior with `aa_do_perms`.
- Dependencies: audit helpers from `lib.c`, label/profile iteration, socket context labels from `lsm.c`, policy DB/DFA traversal, optional secmark support using label parsing from `label.c`.
- Integration role: sits behind `lsm.c` socket hooks for AF-based checks and secmark enforcement; exports sysfs feature descriptors via `aa_sfs_entry_network`.
- Risks: mixed policy paths for PF_UNIX versus generic AF sockets; secmark rules lazily initialize `secid` from label strings, so policy/audit behavior depends on successful parse; `aa_label_sk_perm` skips mediation when target socket carries `kernel_t`.
- Study notes: understand `aa_match_to_prot` first; it is the compact representation of network rule matching. Then read `aa_do_perms` for how rule states become authorization results.

## `sources/bpf-next/security/apparmor/nulldfa.in`
- Purpose: embedded serialized DFA blob included directly into `lsm.c` as `nulldfa_src`.
- Integration role: loaded by `aa_setup_dfa_engine()` via `aa_dfa_unpack`, attached to `nullpdb`, and reused for null/unconfined placeholder policy objects such as `aa_alloc_null`.
- Binary/tooling relevance: this is not source logic but build-time binary data in C initializer form. Its shape must stay compatible with the DFA loader in `match.c`.
- Risks: any corruption or format mismatch breaks early AppArmor initialization and placeholder policy behavior; since it is included raw, there is no schema enforcement beyond runtime unpack/verify.
- Study notes: analyze alongside `aa_setup_dfa_engine()` and `aa_alloc_null()`, not in isolation.

## `sources/bpf-next/security/apparmor/path.c`
- Purpose: pathname rendering for mediation, including namespace/chroot-relative handling, disconnected-path policy, deleted-entry handling, and directory slash normalization.
- Important symbols: `prepend`, `disconnect`, `d_namespace_path`, `aa_path_name`.
- Dependencies: VFS path helpers (`__d_path`, `d_absolute_path`, `dentry_path_raw`), global `aa_g_path_max`, mount namespace tests (`our_mnt`), and path flags from policy/profile configuration.
- Integration role: shared utility for file and mount mediation. Many authorization paths rely on its canonicalized string plus `info` error text for audit.
- Risks: subtle semantics around disconnected mounts, internal mounts, chroot-relative output, and deleted dentries; callers may receive partial names on failure, suitable for audit only, not mediation.
- Study notes: the major branch is “connected absolute path” versus “disconnected/internal path”. `aa_path_name` explicitly documents the audit-only nature of names returned on error.

## `sources/bpf-next/security/apparmor/policy.c`
- Purpose: profile and policy object lifecycle, hierarchy lookup, null/learning profile creation, policy capability checks, and bulk replace/remove operations for loaded policy.
- Important symbols: `aa_alloc_profile`, `aa_free_profile`, `aa_compute_profile_mediates`, `aa_lookupn_profile`, `aa_fqlookupn_profile`, `aa_alloc_null`, `aa_new_learning_profile`, `aa_may_manage_policy`, `aa_replace_profiles`, `aa_remove_profiles`.
- Dependencies: namespace management (`policy_ns.c`), label insertion/replacement/update (`label.c`), DFA/policy DB objects (`match.c`, `policy_compat.c`), file-system interface hooks (`__aafs_*`), capability mediation, serialized policy unpacking (`aa_unpack`).
- Integration role: this is the control plane for loading, replacing, organizing, and deleting AppArmor profiles. It bridges userspace policy blobs into live namespace/profile/label structures.
- Risks: replacement is atomic at the namespace-lock level but involves multiple moving parts: rawdata dedup, placeholder ancestors, rename handling, label replacement, and subtree stale-label updates. Mismanaging parent pointers or proxy/name sharing would break live task/profile transitions.
- Study notes: read `aa_replace_profiles` as the main workflow: unpack, normalize namespace, validate replacements, create missing ancestors/fs entries, install/replace, then call `__aa_labelset_update_subtree`.

## `sources/bpf-next/security/apparmor/policy_compat.c`
- Purpose: compatibility translation from older serialized policy/DFA permission encodings into current internal permission tables.
- Important symbols: `dfa_map_xindex`, `map_old_perms`, `compute_fperms`, `compute_perms`, `remap_dfa_accept`, `aa_compat_map_xmatch`, `aa_compat_map_policy`, `aa_compat_map_file`.
- Binary/tooling relevance: rewrites meaning of accept-table bits from older policy formats, populates modern `aa_perms` arrays, and repurposes DFA accept entries into table indices.
- Dependencies: internal DFA table accessors from `match.h`, permission bit constants from policy unpack headers.
- Integration role: sits in the policy load pipeline after DFA unpack and before runtime matching, ensuring older userspace compiler outputs can still drive modern mediation code.
- Risks: version-dependent bit mapping is dense and historically layered; wrong conversions would silently authorize or deny incorrect operations. The file/documented split between file-policy, xmatch-policy, and generic policy compatibility is important.
- Study notes: the key concept is “old accept tables embedded permissions; new runtime expects accept tables to index permission arrays.” `remap_dfa_accept()` finalizes that shift.

## `sources/bpf-next/security/apparmor/policy_ns.c`
- Purpose: AppArmor policy namespace lifecycle, visibility rules, root/kernel namespace bootstrap, namespace lookup/creation/removal, and teardown behavior.
- Important symbols: global `kernel_t`, `root_ns`, `aa_hidden_ns_name`; functions `aa_ns_visible`, `aa_ns_name`, `aa_prepare_ns`, `__aa_find_or_create_ns`, `__aa_remove_ns`, `aa_alloc_root_ns`, `aa_free_root_ns`.
- Dependencies: policy/profile allocation from `policy.c`, label redirection from `label.c`, credential helpers, and AAFS namespace directory management.
- Integration role: provides the namespace container around profiles and labelsets. Visibility rules here feed label formatting/matching and policy admin/view authorization elsewhere.
- Risks: namespace destruction must coordinate profiles, sub-namespaces, labelset teardown, and proxy redirection of `unconfined` labels to parent/root. Lock ordering uses nested namespace mutexes by level.
- Study notes: `alloc_ns()` creates a namespace plus its built-in `unconfined` profile; `aa_alloc_root_ns()` additionally creates `kernel_t`. Visibility is simple ancestry-based logic, and hidden namespaces stringify as `"---"`.
