## `sources/bpf-next/security/selinux/ss/policydb.c`
Purpose: core SELinux policy database serializer/deserializer plus in-memory indexing, validation, and teardown. It turns the binary policy format into `struct policydb`, enforces version/feature compatibility, and writes the structure back out.

Important symbols/configuration: `policydb_compat[]` gates `policyvers` against expected `SYM_NUM`/`OCON_NUM`; `read_f[]`, `write_f[]`, `destroy_f[]`, and `index_f[]` dispatch per-symbol handlers; `policydb_read()` and `policydb_write()` are the main ABI-facing routines; `policydb_index()` builds fast reverse arrays like `class_val_to_struct`; `policydb_bounds_sanity_check()` validates `bounds` chains for users/roles/types; `filename_trans_*`, `range_tr`, `role_tr`, `ocontexts`, and `genfs` are major policy substructures.

Dependencies: heavy use of `symtab`, `hashtab`, `avtab`, `ebitmap`, `context`, MLS helpers, conditional-policy helpers, SID helpers, and kernel endian/memory APIs. `services.c` consumes the indexed structures for access decisions.

Integration role: this is the load/store boundary for SELinux policy state. `services.c` relies on `process_class`, `process_trans_perms`, `type_attr_map_array`, role/type/user/class indexes, booleans, policy capabilities, filename transitions, and object contexts populated here.

Risks: parser correctness is security-critical. Many paths depend on policy version gates; mismatches can silently reject older/newer features. Constraint parsing uses stack-depth validation but is easy to regress. Lifetime handling is intricate, especially for partially built linked/hash structures on error. `type_attr_map_array` bit numbering and filename transition compatibility mode are easy places for off-by-one or format drift bugs.

Study notes: follow `policydb_read()` top-to-bottom once, then cross-reference the paired `*_read`/`*_write` functions. Pay attention to when IDs are 1-based in policy and converted to 0-based array indexes in memory. The file also shows where kernel-required policy symbols are enforced: `"process"`, `"transition"`, and `"dyntransition"`.

## `sources/bpf-next/security/selinux/ss/policydb.h`
Purpose: type and API definition for the SELinux policy database and on-disk buffer helpers.

Important symbols/configuration: datum structs (`perm_datum`, `class_datum`, `role_datum`, `type_datum`, `user_datum`, etc.), `struct policydb`, `struct ocontext`, `struct genfs`, symbol indices `SYM_*`, object-context indices `OCON_*`, config flags `POLICYDB_CONFIG_MLS`, `REJECT_UNKNOWN`, `ALLOW_UNKNOWN`, and constants like `OBJECT_R`/`OBJECT_R_VAL`. Inline `next_entry()` and `put_entry()` are the low-level binary readers/writers.

Dependencies: includes `symtab`, `avtab`, `sidtab`, `ebitmap`, MLS/context/constraint types. Exposes search helpers used by `services.c`.

Integration role: shared contract between policy load/store code and policy consumers. `services.c` and `sidtab.c` rely on this layout directly for access checks, context conversion, and policy reload.

Risks: many fields are subtly 1-based (`value`, role/type/class IDs) while arrays are 0-based. `struct policy_file` is just a moving pointer plus remaining length, so callers must preserve original base/size themselves if needed. `__randomize_layout` means external code must not rely on field offsets.

Study notes: `policydb` combines symbolic tables, fast index arrays, transition tables, object contexts, and feature bitmaps. The header is the quickest way to understand what `policydb.c` is building.

## `sources/bpf-next/security/selinux/ss/services.c`
Purpose: SELinux security server logic: class/permission mapping, AV computation, SID/context translation, policy load/commit, boolean updates, object-context lookup, audit rule handling, policy export, and several MLS/NetLabel helpers.

Important symbols/configuration: `selinux_set_mapping()` builds kernel-to-policy class/perm maps; `context_struct_compute_av()` is the main TE/constraint/role/bounds decision engine; `security_compute_av()`/`security_compute_av_user()` are public access-vector entry points; `security_compute_sid()` drives transition/member/change SID computation; `security_load_policy()`, `selinux_policy_commit()`, and `selinux_policy_cancel()` implement reload lifecycle; `ocontext_to_sid()` lazily materializes SIDs for non-initial object contexts; boolean and policycap helpers update live policy state. `reject_unknown`/`allow_unknown`, permissive map, neveraudit map, and policycaps materially alter behavior.

Dependencies: central consumer of `policydb`, `sidtab`, conditional policy, MLS, AVC, audit, NetLabel, XFRM, and SELinux global state/RCU infrastructure. Reads structures prepared by `policydb.c` and uses conversion support from `sidtab.c`.

Integration role: this is the runtime bridge from loaded policy to every SELinux decision path. It also orchestrates safe policy replacement and SID table conversion across reloads.

Risks: concurrency is subtle. Many functions rely on RCU plus retry-on-`-ESTALE` when sidtabs freeze or convert. Mapping from kernel class IDs to policy IDs can allow or deny unknowns based on policy flags. Audit/error paths intentionally differ between enforcing and permissive modes. Bounds masking can silently drop permissions unless audited. Policy reload copies only conditional subsets for boolean flips, so ownership/lifetime must stay exact.

Study notes: read in layers: `selinux_set_mapping()`, then `security_compute_av()`, then `security_compute_sid()`, then policy reload functions. `context_struct_to_string()` and `string_to_context_struct()` are the core human/binary translation helpers used widely across audit and conversion paths.

## `sources/bpf-next/security/selinux/ss/services.h`
Purpose: shared declarations for SELinux security-service state and context-conversion helpers.

Important symbols/configuration: `struct selinux_mapping` and `struct selinux_map` define kernel-class to policy-class mapping; `struct selinux_policy` packages `sidtab`, `policydb`, and `latest_granting`; `struct convert_context_args` feeds policy-reload SID conversion.

Dependencies: depends on `policydb.h`; referenced by `services.c` and `sidtab.c`.

Integration role: small but central ABI between the runtime policy engine and SID table conversion logic.

Risks: `selinux_map.perms` is fixed to 32 permission bits, matching the classic AV bitmap width; extended permissions are handled elsewhere. `selinux_policy` is `__randomize_layout`, so only typed field access is safe.

Study notes: this header clarifies that policy reload conversion is a cross-file collaboration: `sidtab.c` owns traversal, `services.c` owns semantic context remapping.

## `sources/bpf-next/security/selinux/ss/sidtab.c`
Purpose: SID table implementation with fast SID→context storage, reverse context→SID hash lookup, live conversion support during policy reload, and optional SID→string cache.

Important symbols/configuration: `sidtab_init()`, `sidtab_set_initial()`, `sidtab_context_to_sid()`, `sidtab_search_entry()`, `sidtab_convert()`, `sidtab_cancel_convert()`, `sidtab_freeze_begin/end()`, and `sidtab_destroy()`. The table uses a tree of fixed-size inner/leaf nodes plus `context_to_sid` hash buckets. Optional cache code is compiled under `CONFIG_SECURITY_SELINUX_SID2STR_CACHE_SIZE > 0`.

Dependencies: context comparison/copy/hash helpers, RCU hashtables, spinlocks, and `services_convert_context()` for reload-time conversion.

Integration role: runtime SID authority for SELinux. `services.c` uses it for almost every SID/context query and for converting old SIDs into a newly loaded policy.

Risks: correctness depends on memory ordering (`smp_load_acquire`, `smp_store_release`) and `frozen`/`convert` state under spinlock. `sidtab_context_to_sid()` performs dual insertion into current and converting sidtabs; failure handling must unwind partially built contexts correctly. `sidtab_search_core()` falls back to `SECINITSID_UNLABELED` when lookup fails or context is invalid unless `force` is used, which is a deliberate semantic choice to understand.

Study notes: the main structure is not a flat array; read `sidtab_level_from_count()`, `sidtab_do_lookup()`, then `sidtab_context_to_sid()`. The conversion path is designed so new SID allocations can continue while a full reload conversion runs.

## `sources/bpf-next/security/selinux/ss/sidtab.h`
Purpose: declarations and layout for the SID table, including tree geometry, conversion metadata, and optional string-cache hooks.

Important symbols/configuration: `struct sidtab_entry`, `union sidtab_entry_inner`, `SIDTAB_*` size/level macros, `struct sidtab_convert_params`, and `struct sidtab`. Inline `sidtab_search()`/`sidtab_search_force()` return contexts directly. Hash size is configured by `CONFIG_SECURITY_SELINUX_SIDTAB_HASH_BITS`.

Dependencies: Linux spinlocks/log2/hashtable plus `context.h`; conversion args come from `services.h`.

Integration role: shared contract for SELinux runtime code, especially `services.c` and `sidtab.c`.

Risks: tree sizing macros are page- and type-size-dependent; changing node layout affects capacity and level calculations. `count` is read lock-free and must only grow monotonically. Cache APIs are no-ops when the config is disabled, so callers must tolerate `-ENOENT`.

Study notes: the comments are important here; they explain which fields are lock-free, spinlock-protected, or RCU-visible.

## `sources/bpf-next/security/selinux/ss/symtab.c`
Purpose: thin wrapper around the generic `hashtab` for SELinux symbol tables keyed by strings.

Important symbols/configuration: `symhash()` implements djb2a hashing; `symcmp()` uses `strcmp`; `symtab_init()`, `symtab_insert()`, and `symtab_search()` expose the API.

Dependencies: `hashtab` plus kernel string/errno helpers.

Integration role: foundational utility used throughout `policydb.c` for classes, roles, types, users, booleans, levels, categories, and per-class/common permissions.

Risks: no ownership or duplicate-resolution logic lives here; callers must manage allocation/freeing and error cleanup. Hash and comparison are case-sensitive raw string operations.

Study notes: simple file, but central to understanding how symbolic names become typed data everywhere else.

## `sources/bpf-next/security/selinux/ss/symtab.h`
Purpose: declaration of the string-keyed SELinux symbol table abstraction.

Important symbols/configuration: `struct symtab` combines a `hashtab` with `nprim`, the count of primary names. Declares `symtab_init`, `symtab_insert`, `symtab_search`.

Dependencies: `hashtab.h`.

Integration role: `nprim` is heavily used by `policydb.c` to size reverse-index arrays and validate policy ID ranges.

Risks: `nprim` is semantic, not derived automatically from table occupancy; callers can populate aliases or synthetic entries separately.

Study notes: the distinction between hashtable entry count and `nprim` matters for symbols like types, levels, and categories where aliases/non-primary entries exist.

## `sources/bpf-next/security/selinux/status.c`
Purpose: maintains the mmap-exposed SELinux status page used by userspace to observe enforcement and policy reload changes without syscalls.

Important symbols/configuration: `selinux_kernel_status_page()` lazily allocates and initializes the page; `selinux_status_update_setenforce()` and `selinux_status_update_policyload()` update fields under sequence-lock style semantics using `sequence` and `smp_wmb()` barriers.

Dependencies: SELinux global state, `enforcing_enabled()`, and `security_get_allow_unknown()`.

Integration role: userspace-facing notification path for AVC/policy state changes, coordinated with policy reload and setenforce operations in the wider SELinux subsystem.

Risks: sequence updates must remain paired and ordered, or userspace readers can observe torn state. The page is optional and lazily allocated, so callers must handle absence until first access.

Study notes: this is a small file, but it shows the kernel/userspace ABI shape for `/selinux/status`: version, sequence, enforcing, policyload, deny_unknown.

## `sources/bpf-next/security/selinux/xfrm.c`
Purpose: SELinux integration for IPsec/XFRM security contexts, including allocation, cloning/freeing, policy/state authorization, and packet SID extraction.

Important symbols/configuration: `selinux_xfrm_alloc_user()` validates an LSM/SELinux XFRM context string, converts it to a SID, and checks `ASSOCIATION__SETCONTEXT`; `selinux_xfrm_policy_lookup()`, `selinux_xfrm_state_pol_flow_match()`, `selinux_xfrm_sock_rcv_skb()`, and `selinux_xfrm_postroute_last()` enforce labeled/unlabeled traffic rules; `selinux_xfrm_skb_sid_ingress()` and `selinux_xfrm_skb_sid_egress()` derive peer/session SIDs. Global `selinux_xfrm_refcount` tracks labeled XFRM objects.

Dependencies: XFRM networking types, SELinux AVC, `security_context_to_sid()`, `security_sid_to_context()`, and object-security helpers.

Integration role: network/IPsec boundary for SELinux labels. It translates policy contexts to transport-layer security labels and enforces association permissions during packet processing and SA/policy management.

Risks: strict dependence on `ctx_doi == XFRM_SC_DOI_LSM` and `ctx_alg == XFRM_SC_ALG_SELINUX`; malformed or oversized user contexts are rejected early. Ingress path can fail if multiple stacked SAs carry inconsistent SIDs. Unlabeled traffic is explicitly checked rather than implicitly allowed.

Study notes: follow the lifecycle: allocate user-provided context, attach to policy/state, authorize flow/policy match, then extract peer SIDs on ingress/egress. The file is largely policy-enforcement glue, not policy storage.

## `sources/bpf-next/security/smack/Kconfig`
Purpose: Kconfig toggles for the Smack LSM and its optional features.

Important symbols/configuration: `CONFIG_SECURITY_SMACK` is the root option; it selects `NETLABEL` and `SECURITY_NETWORK` and depends on `NET`, `INET`, and `SECURITY`. Optional features are `CONFIG_SECURITY_SMACK_BRINGUP`, `CONFIG_SECURITY_SMACK_NETFILTER`, and `CONFIG_SECURITY_SMACK_APPEND_SIGNALS`.

Dependencies: build-time dependencies on networking and netfilter features.

Integration role: these options directly control code paths visible in `smack.h` and `smack_access.c`, especially bringup-mode behavior, secmark labeling, and signal access semantics.

Risks: toggles change security semantics, not just instrumentation. `APPEND_SIGNALS` redefines how signal delivery is mediated; `BRINGUP` allows/reporting behavior that affects audit and rule interpretation.

Study notes: this file explains several preprocessor branches that appear later in Smack headers and access checks.

## `sources/bpf-next/security/smack/Makefile`
Purpose: build composition for the Smack LSM objects.

Important symbols/configuration: `obj-$(CONFIG_SECURITY_SMACK) := smack.o`; base objects are `smack_lsm.o smack_access.o smackfs.o`; `smack_netfilter.o` is added only with `CONFIG_SECURITY_SMACK_NETFILTER`.

Dependencies: tied directly to Kconfig symbols from `security/smack/Kconfig`.

Integration role: defines which implementation files participate in the final Smack kernel object and which optional network labeling path is compiled.

Risks: build-time omission is semantic omission; optional networking enforcement code simply does not exist without the config.

Study notes: useful for scoping the visible subset: `smack_access.c` and `smack.h` are core, while netfilter labeling is optional.

## `sources/bpf-next/security/smack/smack.h`
Purpose: primary Smack data-structure and API header covering labels, per-object blobs, rule records, network labeling structures, audit helpers, and inline accessors into LSM blobs.

Important symbols/configuration: `struct smack_known` is the central shared-label object with secid, NetLabel secattr, and rule list; per-object blobs include `superblock_smack`, `socket_smack`, `inode_smack`, and `task_smack`; access bits include `MAY_TRANSMUTE`, `MAY_LOCK`, `MAY_BRINGUP`, and derived `MAY_DELIVER`; label constants include `SMK_LABELLEN`, `SMK_LONGLABEL`, and CIPSO defaults. Preprocessor flags `SMACK_IPV6_PORT_LABELING` and `SMACK_IPV6_SECMARK_LABELING` derive from IPv6/netfilter configs.

Dependencies: Linux LSM, networking, audit, IPC/message types, NetLabel, and config-driven feature branches.

Integration role: shared ABI for Smack implementation files. It defines how credentials, inodes, sockets, IPC objects, and keys carry Smack state and exposes the helpers used by access-control code.

Risks: many semantics are compile-time gated. Shared labels are pointer-identity objects that are never modified or deleted in place, so callers rely on address equality for fast comparisons. Blob accessor helpers assume correct `smack_blob_sizes` offsets.

Study notes: read this before `smack_access.c`; it explains why comparisons often use pointer equality and how special labels like `"*"`, `"^"`, `"_"`, `"@"`, and `"?"` are treated.

## `sources/bpf-next/security/smack/smack_access.c`
Purpose: core Smack label/rule management, access checking, audit logging, label parsing/import, secid translation, NetLabel population, and privilege gating.

Important symbols/configuration: predefined labels `smack_known_huh`, `hat`, `star`, `floor`, `web`; `smk_access_entry()` searches explicit rules; `smk_access()` implements the main special-case and rule-based decision logic; `smk_tskacc()` and `smk_curacc()` layer task rules and capability override; `smk_parse_label_len()`, `smk_parse_smack()`, `smk_import_entry()`, and `smk_import_valid_label()` manage canonical shared labels; `smack_populate_secattr()` creates NetLabel metadata; `smack_privileged_cred()` enforces `onlycap` restrictions. `CONFIG_SECURITY_SMACK_BRINGUP` and `CONFIG_AUDIT` materially change behavior and logging.

Dependencies: `smack.h`, kernel list/RCU/mutex primitives, fs/sched APIs, capabilities, and NetLabel category helpers.

Integration role: principal Smack enforcement engine for subject/object access and label canonicalization. Other Smack hooks consume these helpers rather than reimplementing rule logic.

Risks: security decisions mix hardcoded label semantics with explicit rules; order matters. Pointer equality on canonical labels is intentional and required for fast path correctness. Label import never deletes entries, so label set growth is monotonic. Bringup mode can return positive nonzero statuses that mean “allowed but noteworthy,” which callers must interpret correctly.

Study notes: the best entry sequence is `smk_access()`, then `smk_tskacc()`, then label import functions. The hardcoded semantics for `"*"`, `"@"`, `"^"`, and `"_"` are the key to understanding why some accesses bypass ordinary rule lookup.
