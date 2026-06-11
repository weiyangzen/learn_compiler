## `sources/bpf-next/security/tomoyo/common.c`
- Purpose: central control-plane for TOMOYO securityfs interfaces, policy/profile serialization, manager authorization, namespace-aware reads/writes, supervisor query handling, stats, and built-in policy loading.
- Important symbols/config: string tables (`tomoyo_mode`, `tomoyo_mac_keywords`, `tomoyo_condition_keyword`, `tomoyo_path_keyword`, `tomoyo_socket_keyword`), namespace globals (`tomoyo_namespace_list`, `tomoyo_namespace_enabled`), manager toggle (`tomoyo_manage_by_non_root`), query queues/waitqueues, stat counters, and interface dispatch in `tomoyo_open_control()`.
- Core flows: `tomoyo_read_control()` / `tomoyo_write_control()` wrap all `/sys/kernel/security/tomoyo/*` file IO; `tomoyo_parse_policy()` handles `delete` and namespace prefixes; `tomoyo_write_domain()`, `tomoyo_write_exception()`, `tomoyo_write_profile()`, `tomoyo_write_manager()`, `tomoyo_write_stat()` dispatch updates; corresponding read functions emit policy text incrementally via `tomoyo_io_buffer`.
- Dependencies: relies heavily on types/prototypes from `common.h`; update helpers from `domain.c`, parsing helpers elsewhere (`tomoyo_write_file`, `tomoyo_write_group`, `tomoyo_write_misc`, network writers), memory/name helpers, audit/logging, and kernel primitives (`SRCU`, `mutex`, `copy_to_user`, wait queues, RCU task lookup).
- Integration role: this is the user/kernel boundary for TOMOYO policy management and the runtime supervisor path (`tomoyo_supervisor()`); it also converts in-kernel state back into canonical policy text, so userland tools and built-in policy parsing both depend on its formats staying stable.
- Risks: many state machines in `head->r.*`/`head->w.*` are subtle; partial flush semantics and queue pointers require referenced strings to stay alive; policy parsing mutates input buffers in place; query list removal in `tomoyo_write_answer()` races intentionally with readers and relies on list discipline; `tomoyo_manager()` gates all writes and mixes UID checks with manager-entry matching.
- Study notes: trace `tomoyo_write_control()` first, then `tomoyo_parse_policy()`, then per-interface handlers; for read paths, follow `tomoyo_flush()` and the `r.step` state machines; `tomoyo_supervisor()` is the main enforcing/learning-mode fork and links audit, auto-learning, and userspace approval.

## `sources/bpf-next/security/tomoyo/common.h`
- Purpose: master header defining TOMOYO enums, core structs, shared globals, function prototypes, and a few key inline helpers/macros.
- Important symbols/config: policy/action enums (`tomoyo_mac_index`, ACL type enums, profile/mode enums, group/transition/stat enums), interface enum (`tomoyo_securityfs_interface_index`), and `TOMOYO_RETRY_REQUEST`.
- Key data structures: `tomoyo_request_info` carries all permission-check context; `tomoyo_path_info` / `tomoyo_name_union` / `tomoyo_number_union` / `tomoyo_ipaddr_union` model canonicalized policy operands; `tomoyo_condition` stores packed variable-length condition payloads; `tomoyo_domain_info`, `tomoyo_profile`, `tomoyo_policy_namespace`, and `tomoyo_io_buffer` are the central runtime objects.
- Dependencies: kernel VFS, networking, LSM, cred, poll, mount, exec, and SRCU infrastructure headers; almost every TOMOYO `.c` file includes this header.
- Integration role: establishes ABI-like internal contracts across files, especially enum ordering and packed memory layouts that multiple files assume when printing, parsing, matching, or GC-ing objects.
- Risks: many arrays in `.c` files are indexed directly by these enums, so ordering changes are dangerous; packed trailing-layout structs (`tomoyo_condition`) are manually walked in several places; `list_for_each_cookie` and `tomoyo_task()` encapsulate nontrivial concurrency/layout assumptions.
- Study notes: use this file as the index for the subsystem; when reading implementation files, map each permission path back to `tomoyo_request_info.param.*` and the matching ACL struct defined here.

## `sources/bpf-next/security/tomoyo/condition.c`
- Purpose: parses textual condition clauses into packed `struct tomoyo_condition` objects and evaluates them against runtime request state, inode metadata, argv/envp, and exec realpath/symlink data.
- Important symbols/config: global `tomoyo_condition_list`; parsing helpers (`tomoyo_parse_argv()`, `tomoyo_parse_envp()`, `tomoyo_get_transit_preference()`, `tomoyo_get_condition()`); evaluation helpers (`tomoyo_scan_bprm()`, `tomoyo_scan_exec_realpath()`, `tomoyo_condition()`).
- Dependencies: `common.h` structures/enums, string canonicalization/name storage, numeric/name/group parsers, `tomoyo_dump_page()` from `domain.c`, VFS inode metadata, and policy-lock based dedup via `tomoyo_commit_condition()`.
- Integration role: attaches optional conditions to domain ACLs through `tomoyo_update_domain()` and later decides whether an otherwise matching ACL actually grants access.
- Risks: `tomoyo_get_condition()` does a two-pass parse that temporarily overwrites delimiters in the caller buffer and reconstructs them; the packed trailing-object layout is manually traversed in both parse and free paths; condition evaluation mixes range semantics and bitmask semantics, so enum misuse can silently change meaning.
- Study notes: understand the dry-run/allocate/rerun structure in `tomoyo_get_condition()`; then compare the memory walk in `tomoyo_condition()` with `tomoyo_del_condition()` in `gc.c` to confirm layout symmetry.

## `sources/bpf-next/security/tomoyo/domain.c`
- Purpose: owns domain/namespace lifecycle, generic policy insertion for exception and domain ACLs, transition-control and aggregator directives, exec-time domain transition, and environment-variable screening during exec.
- Important symbols/config: globals `tomoyo_kernel_domain` and `tomoyo_domain_list`; generic mutators `tomoyo_update_policy()` / `tomoyo_update_domain()`; transition machinery (`tomoyo_write_transition_control()`, `tomoyo_transition_type()`, `tomoyo_assign_domain()`); exec path `tomoyo_find_next_domain()`.
- Dependencies: condition parsing from `condition.c`, string/group/name memory helpers, execute/env permission checks from `file.c`/`environ.c`, loader state (`tomoyo_policy_loaded`), kernel exec internals (`linux_binprm`, argument page scanning).
- Integration role: this is the runtime heart of TOMOYO’s domain model. `execve()` resolution flows through aggregators, execute ACL checks, optional transition preferences, transition-control policies, namespace rules, and automatic domain creation.
- Risks: domain creation and transition are concurrency-sensitive and depend on policy/profile readiness; namespace jumps are intentionally restricted for automatic transitions; failures in enforcing vs non-enforcing modes diverge sharply and can set sticky domain flags like `TOMOYO_DIF_TRANSITION_FAILED`.
- Study notes: follow `tomoyo_find_next_domain()` end-to-end; it touches most subsystem concepts. `tomoyo_environ()` is a separate post-transition exec scan that enforces `misc env` ACLs after the domain has already been chosen.

## `sources/bpf-next/security/tomoyo/environ.c`
- Purpose: implements `misc env` domain ACL parsing and enforcement for environment-variable names.
- Important symbols/config: matcher `tomoyo_check_env_acl()`, audit path `tomoyo_audit_env_log()`, public permission check `tomoyo_env_perm()`, writer `tomoyo_write_env()`, and dispatcher `tomoyo_write_misc()`.
- Dependencies: generic ACL traversal via `tomoyo_check_acl()`, supervisor/audit via `tomoyo_supervisor()`, pattern matching via `tomoyo_path_matches_pattern()`, and domain update infrastructure via `tomoyo_update_domain()`.
- Integration role: used from `domain.c:tomoyo_environ()` during exec-time environment scanning; also participates in domain policy text parsing through `misc` directives.
- Risks: only variable names are enforced here, not values; malformed names containing `=` are rejected during policy write; retry behavior comes from the supervisor loop in `tomoyo_env_perm()`.
- Study notes: this file is small and representative of TOMOYO’s standard pattern: ACL-specific match function + audit formatter + public permission wrapper + policy writer.

## `sources/bpf-next/security/tomoyo/file.c`
- Purpose: implements file-related ACL storage, matching, auditing, and permission checks for path, path+number, path+path, mkdev, mount directives, plus execute-specific transition-preference capture.
- Important symbols/config: enum-to-MAC mapping tables (`tomoyo_p2mac`, `tomoyo_pn2mac`, `tomoyo_pp2mac`, `tomoyo_pnnn2mac`); union helpers (`tomoyo_compare_name_union()`, `tomoyo_compare_number_union()`); ACL writers/mergers (`tomoyo_update_*_acl()`); public permission entry points (`tomoyo_check_open_permission()`, `tomoyo_path_perm()`, `tomoyo_mkdev_perm()`, `tomoyo_path2_perm()`, `tomoyo_execute_permission()`, `tomoyo_write_file()`).
- Dependencies: condition-aware domain matching from `domain.c`, pathname canonicalization helpers (`tomoyo_realpath_from_path`, `tomoyo_encode`), number/name/group parsers, audit supervisor, and VFS metadata via `tomoyo_obj_info`.
- Integration role: this is the main enforcement layer for file-system operations and the parser backend for `file ...` policy lines. `tomoyo_execute_permission()` feeds exec transition preference back into `domain.c`.
- Risks: directory operations depend on trailing-slash normalization (`tomoyo_add_slash()`), so missing slash handling changes policy identity; merged ACLs bit-pack multiple permissions, making delete semantics subtractive rather than record-based; enforcement result is later relaxed to success when mode is not enforcing.
- Study notes: distinguish operation families by ACL struct: one-path, two-path, path+number, mkdev, mount. The writer dispatch in `tomoyo_write_file()` mirrors the matcher families.

## `sources/bpf-next/security/tomoyo/gc.c`
- Purpose: reclaims deleted policy objects, shared strings/conditions/groups, dead domains, and detached `tomoyo_io_buffer` instances with SRCU- and IO-buffer-awareness.
- Important symbols/config: `tomoyo_io_buffer_list` plus its spinlock, deletion helpers (`tomoyo_del_*`), reachability checks (`tomoyo_struct_used_by_io_buffer()`, `tomoyo_name_used_by_io_buffer()`), collector passes (`tomoyo_collect_entry()`), and async worker `tomoyo_gc_thread()`.
- Dependencies: all major runtime structures from `common.h`, memory accounting from `memory.c`, policy lists/domains/namespaces defined elsewhere, and `tomoyo_notify_gc()` calls from control-file open/close paths.
- Integration role: TOMOYO uses logical deletion (`is_deleted`) first; this file performs the deferred physical free once SRCU readers, IO buffers, and domain users no longer reference objects.
- Risks: GC correctness depends on subtle sequencing: unlink from list, drop lock, `synchronize_srcu()`, then extra checks for IO buffers and domain user counts; `tomoyo_struct_used_by_io_buffer()` dereferences `head->w.domain` without explicit NULL guard, relying on control-flow/state invariants.
- Study notes: pair this file with `memory.c`, `common.c` read/write state, and `condition.c` layout walking. The subsystem’s lifetime model is clearer after reading `tomoyo_try_to_gc()`.

## `sources/bpf-next/security/tomoyo/group.c`
- Purpose: manages path/number/address group membership updates and group-based matching during ACL evaluation.
- Important symbols/config: duplicate checks (`tomoyo_same_*_group`), writer `tomoyo_write_group()`, and public match helpers `tomoyo_path_matches_group()`, `tomoyo_number_matches_group()`, `tomoyo_address_matches_group()`.
- Dependencies: group allocation/refcounting from `memory.c:tomoyo_get_group()`, parsers for number/address unions, pattern matching for path groups, and generic exception-policy insertion via `tomoyo_update_policy()`.
- Integration role: group indirection is used across file/network/condition policies to share reusable sets of names, numeric ranges, or addresses.
- Risks: number/address group matching is overlap/range based, not exact-membership based; writer forbids nested group references by rejecting `@...` for number/address members; correctness assumes group refcounts are maintained across all ACL users.
- Study notes: when a policy field allows `@group`, the actual resolution usually happens through helpers in this file or through union helpers that call into it.

## `sources/bpf-next/security/tomoyo/load_policy.c`
- Purpose: optional boot-time userspace policy loader trigger when TOMOYO is configured to rely on an external loader rather than omitted-userspace mode.
- Important symbols/config: boot params `TOMOYO_loader=` and `TOMOYO_trigger=`, defaults from `CONFIG_SECURITY_TOMOYO_POLICY_LOADER` and `CONFIG_SECURITY_TOMOYO_ACTIVATION_TRIGGER`, and `tomoyo_load_policy()`.
- Dependencies: kernel path lookup, `call_usermodehelper()`, global `tomoyo_policy_loaded`, and `tomoyo_check_profile()` from `common.c`.
- Integration role: bridges early exec of a configured trigger program to running the userspace policy initializer, which then populates securityfs policy files.
- Risks: single-shot `done` flag means only the first trigger execution matters; if loader binary does not exist, TOMOYO explicitly stays inactive; activation depends on exact filename match against the trigger string.
- Study notes: small but operationally important. It explains how policy may appear absent until a specific boot-time exec path runs.

## `sources/bpf-next/security/tomoyo/memory.c`
- Purpose: centralizes policy memory accounting/quota enforcement, shared name interning, group allocation, and initial namespace/domain bootstrap.
- Important symbols/config: quotas/counters (`tomoyo_memory_used`, `tomoyo_memory_quota`), alloc helpers (`tomoyo_memory_ok()`, `tomoyo_commit_ok()`), name store (`tomoyo_name_list`, `tomoyo_get_name()`), group allocator (`tomoyo_get_group()`), and boot initializer `tomoyo_mm_init()`.
- Dependencies: `tomoyo_policy_lock`, namespace/domain globals, hash helpers, and `tomoyo_fill_path_info()` for canonical string metadata.
- Integration role: almost every persistent TOMOYO object is created through these helpers; name interning is especially foundational because many equality checks rely on pointer identity after interning.
- Risks: memory quotas are enforced only for tracked categories and depend on `ksize()`; `tomoyo_warn_oom()` can panic during initialization if policy is not yet loaded; pointer-identity-based dedup requires all long-lived strings to come through `tomoyo_get_name()`.
- Study notes: understand this file before reasoning about duplicate detection in other files; many “same_*” checks compare interned pointers, not strings.

## `sources/bpf-next/security/tomoyo/mount.c`
- Purpose: enforces `file mount` ACLs for mount/remount/bind/move/shared/private/slave/unbindable operations and formats corresponding audit records.
- Important symbols/config: special-operation name table `tomoyo_mounts`, matcher `tomoyo_check_mount_acl()`, internal permission path `tomoyo_mount_acl()`, and public entry `tomoyo_mount_permission()`.
- Dependencies: file-system type lookup (`get_fs_type()`/`put_filesystem()`), path resolution/canonicalization, generic ACL traversal/audit, and `tomoyo_obj_info` for mount target/device metadata.
- Integration role: converts Linux mount flag combinations into TOMOYO’s normalized policy vocabulary, then checks a `TOMOYO_TYPE_MOUNT_ACL` against device name, mountpoint, fs type, and flags.
- Risks: semantics differ based on `need_dev` (`0`, `1`, `-1`), with bind/move treating `dev_name` as a directory and some special operations ignoring it entirely; invalid combinations of propagation flags are rejected before policy lookup.
- Study notes: compare the normalization in `tomoyo_mount_permission()` with the textual serialization in `common.c:tomoyo_print_entry()` and `file.c:tomoyo_write_file()` to see the full parse/check/print cycle for mount ACLs.
