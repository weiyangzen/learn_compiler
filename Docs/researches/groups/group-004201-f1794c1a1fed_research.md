## `sources/bpf-next/security/selinux/include/security.h`
Purpose: central SELinux security-server interface header, defining SIDs/classes constants, policy version limits, mount-label flags, runtime `selinux_state`, access-decision structs, and the main policy/context lookup APIs.

Important symbols/configuration: `POLICYDB_VERSION_*` pins supported binary policy formats; `selinux_state` holds initialization, policycap bits, status page, and the current policy under RCU; `enforcing_enabled()` and `selinux_initialized()` use acquire/release or `READ_ONCE` for race-safe state reads; many `selinux_policycap_*()` helpers gate feature behavior; `SECURITY_FS_USE_*` describes per-filesystem labeling modes.

Dependencies/integration: pulls in kernel concurrency/types headers plus SELinux `flask.h` and `policycap.h`; nearly every SELinux source file depends on these declarations for SID translation, access-vector computation, policy load/commit/cancel, NetLabel interop, and status updates.

Risks/study notes: this is an ABI-like contract inside SELinux, so version/max constants and capability indices must stay aligned with policy compiler/userspace; many helpers hide configuration changes behind inline stubs, which can make features appear present but inert; note the explicit deprecation behavior of `checkreqprot_get()`.

## `sources/bpf-next/security/selinux/include/xfrm.h`
Purpose: declares SELinux hooks for XFRM/IPsec policy and state labeling, lookup, flow matching, and packet/session SID extraction.

Important symbols/configuration: `CONFIG_SECURITY_NETWORK_XFRM` controls whether the real implementation is active; `selinux_xfrm_refcount` drives `selinux_xfrm_enabled()`; `selinux_xfrm_notify_policyload()` bumps route generation IDs across all net namespaces after policy reload.

Dependencies/integration: depends on networking/XFRM headers and audit data types; these hooks sit between SELinux socket/packet checks and the kernel XFRM stack.

Risks/study notes: the `#else` side returns success/no-op and sets `SECSID_NULL`, so callers must treat “feature compiled out” differently from “packet unlabeled”; policy reload has network-wide routing cache implications.

## `sources/bpf-next/security/selinux/initcalls.c`
Purpose: aggregates SELinux subsystem initcalls into one device-initcall entrypoint.

Important symbols/configuration: `selinux_initcall()` runs `init_sel_fs()`, network port/node/interface/netlink init, then optional InfiniBand and netfilter init under config guards; it preserves the first nonzero error while continuing later initializers.

Dependencies/integration: depends on prototypes from `initcalls.h`; used from the SELinux LSM definition to bring up selinuxfs and policy-derived caches.

Risks/study notes: initialization is intentionally best-effort across subsystems, so later pieces may come up even if an earlier component failed; study the called init functions for actual resource ownership and failure impact.

## `sources/bpf-next/security/selinux/netif.c`
Purpose: maintains an RCU-protected cache mapping `(net namespace, ifindex)` to SELinux interface SID because net devices do not carry SELinux labels directly.

Important symbols/configuration: `SEL_NETIF_HASH_SIZE` and `SEL_NETIF_HASH_MAX` bound cache size; `sel_netif_sid()` is the fast path, `sel_netif_sid_slow()` resolves via `security_netif_sid(dev->name, sid)` and opportunistically caches; notifier removes entries on `NETDEV_DOWN`.

Dependencies/integration: uses `netif_security_struct` from `objsec.h`, kernel netdevice/notifier APIs, and the central policy lookup in `security.h`; initialized by `sel_netif_init()` from the common init path.

Risks/study notes: comment says only init network namespace is effectively supported despite namespace keying; `sel_netif_flush()` uses `list_for_each_entry` while deleting current nodes, which is worth careful review; allocation failure does not fail lookup, only disables caching for that entry.

## `sources/bpf-next/security/selinux/netlabel.c`
Purpose: SELinux/NetLabel glue for translating between packet/socket labels and SELinux SIDs, caching conversions, and driving labeling during socket lifecycle and packet I/O.

Important symbols/configuration: socket-side cache lives in `sk_security_struct->nlbl_secattr` and `nlbl_state`; `selinux_netlbl_skbuff_getsid()`/`setsid()` handle packet label ingress/egress; `selinux_netlbl_socket_post_create()`, `_connect*()`, `_inet_conn_request()`, and SCTP helpers keep transport state aligned with labeling behavior.

Dependencies/integration: depends on NetLabel APIs, socket internals, SELinux object security accessors, and `security_netlbl_sid_to_secattr()` / `_secattr_to_sid()` from `security.h`; complements AVC permission checks in receive paths.

Risks/study notes: behavior changes sharply with `netlbl_enabled()` and family checks; cached secattrs must match current socket SID or they are ignored; many paths return success for unsupported families, so correctness depends on callers layering additional checks.

## `sources/bpf-next/security/selinux/netlink.c`
Purpose: implements SELinux-specific netlink event notifications, currently for enforcing-mode changes and policy reloads.

Important symbols/configuration: `selnl` is a global kernel netlink socket created on `NETLINK_SELINUX`; `selnl_msglen()` and `selnl_add_payload()` encode fixed message bodies for `SELNL_MSG_SETENFORCE` and `SELNL_MSG_POLICYLOAD`; broadcasts go to `SELNLGRP_AVC`.

Dependencies/integration: uses kernel netlink APIs and SELinux netlink UAPI structs; `selnl_notify_setenforce()` and `selnl_notify_policyload()` are invoked from policy/enforcement update paths such as selinuxfs writes.

Risks/study notes: unsupported message types hit `BUG()`, so enum/table drift is fatal; allocation failure only logs OOM and drops the notification; `sel_netlink_init()` panics if the socket cannot be created.

## `sources/bpf-next/security/selinux/netnode.c`
Purpose: caches policy-derived SIDs for network node addresses to avoid per-packet policy lookups.

Important symbols/configuration: combined IPv4/IPv6 hash table with `SEL_NETNODE_HASH_SIZE` buckets and per-bucket eviction limit `SEL_NETNODE_HASH_BKT_LIMIT`; `sel_netnode_sid()` is the RCU fast path and `_slow()` resolves via `security_node_sid()` before caching.

Dependencies/integration: uses `netnode_security_struct` from `objsec.h`, IPv4/IPv6 helpers, and the central policy service; initialized and flushed via init/reload flows.

Risks/study notes: bucket overflow evicts tail entries instead of resizing, so hot-collision workloads can thrash; hashing only the last IPv6 32 bits is cheap but collision-prone; like other caches, allocation failure degrades performance rather than correctness.

## `sources/bpf-next/security/selinux/netport.c`
Purpose: caches `(protocol, port)` to SID mappings for fast port label lookup.

Important symbols/configuration: `SEL_NETPORT_HASH_SIZE`/`SEL_NETPORT_HASH_BKT_LIMIT` shape a bounded hash cache; `sel_netport_sid_slow()` resolves through `security_port_sid()` and inserts a cached `netport_security_struct`; flush clears all buckets on policy changes.

Dependencies/integration: uses RCU plus a spinlock, relies on `objsec.h` structures and `security.h` port SID lookup, and is initialized from the SELinux initcall path.

Risks/study notes: like `netnode.c`, bounded buckets trade memory predictability for possible churn under collisions; failures in policy lookup warn and propagate, while memory allocation failures are intentionally non-fatal.

## `sources/bpf-next/security/selinux/nlmsgtab.c`
Purpose: maps userspace netlink message types to SELinux permissions for audited authorization checks.

Important symbols/configuration: static tables for route, tcpdiag, xfrm, and audit message families; `selinux_nlmsg_lookup()` optionally collapses checks to extended-permission umbrella ops when `selinux_policycap_netlink_xperm()` is enabled; `BUILD_BUG_ON()` assertions enforce that kernel message enums still match the curated tables.

Dependencies/integration: depends on `flask.h`, `av_permissions.h`, and policycap helpers from `security.h`; called when SELinux authorizes netlink sends against socket security classes.

Risks/study notes: table maintenance is brittle by design, and kernel enum growth requires explicit updates; unhandled classes return `-ENOENT`, which callers must treat as “no userspace messaging allowed / unknown class,” not a transient error.

## `sources/bpf-next/security/selinux/selinuxfs.c`
Purpose: implements `selinuxfs`, the pseudo-filesystem userspace uses to inspect policy state, load policy, toggle enforcing, query computed labels/access decisions, edit booleans, and read status/policy blobs.

Important symbols/configuration: `enum sel_inos` defines stable inode roles; `selinux_fs_info` tracks dynamic boolean/class directories and pending boolean state; file ops expose nodes like `load`, `enforce`, `policy`, `status`, `booleans/*`, `class/*`, `policy_capabilities/*`; policy replacement uses temporary `.swapover` directories and `d_exchange()` to atomically swap boolean/class trees.

Dependencies/integration: ties together AVC, audit, IMA measurement, status-page mmap support, policy load/commit/cancel APIs, security server queries, and VFS helpers; `init_sel_fs()` registers/mounts the filesystem and captures the `null` special file path in `selinux_null`.

Risks/study notes: many interfaces are permission-gated through SELinux itself (`avc_has_perm` against `SECINITSID_SECURITY`); several legacy writes are intentionally accepted-but-ignored with `pr_err_once`; policy load is multi-phase and must keep selinuxfs dynamic metadata in sync with the committed policy; there is heavy VFS lifetime/rename complexity here.

## `sources/bpf-next/security/selinux/ss/avtab.c`
Purpose: core implementation of the SELinux access vector table, the hashed rule store for allow/audit/type-transition and extended-permission entries.

Important symbols/configuration: `avtab_insert()` maintains bucket ordering via `avtab_node_cmp()` and rejects duplicate non-xperm rules; `avtab_read_item()` parses both old and new binary policy formats and validates version-specific features like xperms/conditional xperms; `avtab_alloc()` sizes the hash table from rule count, capped by `MAX_AVTAB_HASH_BUCKETS`; slab caches are initialized by `avtab_cache_init()`.

Dependencies/integration: depends on `policydb`, policy-file I/O helpers, and `avtab.h` types; read/write paths are part of policy binary import/export, while search helpers support runtime services and conditional evaluation.

Risks/study notes: policy-version conditionals are dense and security-critical; duplicate handling differs between normal and conditional tables; xperm entries allocate separate slab objects, so insertion/destruction correctness matters for leak safety.

## `sources/bpf-next/security/selinux/ss/avtab.h`
Purpose: type definitions and API for SELinux access vector tables.

Important symbols/configuration: `struct avtab_key` encodes source type, target type, class, and a `specified` mask covering allow/audit/type/xperm variants plus `AVTAB_ENABLED`; `struct avtab_extended_perms` stores 256-bit permission blocks keyed by subtype/driver; `struct avtab`, `avtab_node`, and helper prototypes define allocation, search, read/write, and non-unique insertion.

Dependencies/integration: imports `security.h` for shared permission bitmap types and is used by policy parsing, runtime access computation, and conditional-policy handling.

Risks/study notes: `AVTAB_ENABLED_OLD` versus `AVTAB_ENABLED` reflects on-disk compatibility baggage; callers must respect that type rules and xperm rules have different uniqueness semantics.

## `sources/bpf-next/security/selinux/ss/conditional.c`
Purpose: implements SELinux conditional policy booleans, conditional expression evaluation, conditional AV rule parsing/serialization, and duplication logic for policy cloning.

Important symbols/configuration: `cond_evaluate_expr()` evaluates reverse-polish boolean expressions with depth limit `COND_EXPR_MAXDEPTH`; `evaluate_cond_node()` toggles `AVTAB_ENABLED` bits on true/false rule lists based on current boolean state; `cond_read_list()` builds `te_cond_avtab` from policy binary data, while `cond_policydb_dup()` clones boolean tables and conditional rules for policy duplication.

Dependencies/integration: depends on `conditional.h`, `services.h`, `avtab` search/insert helpers, and `policydb`/`hashtab` infrastructure; runtime access computation later merges `te_cond_avtab` into decisions via `cond_compute_av()` / `_xperms()`.

Risks/study notes: expression invalidity intentionally disables all affected rules; conditional type rules get extra conflict checks against both base and conditional AV tables; duplication paths are nontrivial because rule identity is represented by inserted `avtab_node *`, not standalone rule IDs.

## `sources/bpf-next/security/selinux/ss/conditional.h`
Purpose: public internal definitions for conditional policy expressions, conditional rule lists, and supporting APIs.

Important symbols/configuration: defines expression operators `COND_BOOL` through `COND_NEQ`, `COND_EXPR_MAXDEPTH`, `struct cond_expr`, `cond_av_list`, and `cond_node`; exposes init/destroy/read/write/evaluate/duplication functions and decision-merging helpers.

Dependencies/integration: bridges generic policydb/symtab/avtab types with the UAPI-ish include `../include/conditional.h`; included by conditional policy parser/runtime code.

Risks/study notes: the structures directly model on-disk policy conditionals and runtime enabled-state toggling, so layout and semantics are tightly coupled to parser and evaluator behavior.

## `sources/bpf-next/security/selinux/ss/constraint.h`
Purpose: data model for SELinux constraint expressions and constraint lists used to impose extra checks beyond TE/RBAC grants.

Important symbols/configuration: `constraint_expr` supports boolean composition (`NOT/AND/OR`), attribute-vs-attribute or attribute-vs-name comparisons, attribute selectors such as `CEXPR_USER/ROLE/TYPE/TARGET/XTARGET` and MLS level-comparison flags, and operators `EQ/NEQ/DOM/DOMBY/INCOMP`; `constraint_node` binds expressions to permission bitmasks.

Dependencies/integration: depends on `ebitmap` and a forward-declared `type_set`; it is a structural header consumed by constraint parsing/evaluation code elsewhere.

Risks/study notes: `CEXPR_MAXDEPTH` is small, suggesting bounded evaluation complexity; the mixed role/type/user/MLS semantics make this area easy to misread without the evaluator.

## `sources/bpf-next/security/selinux/ss/context.c`
Purpose: provides hashing for internal SELinux `struct context` values.

Important symbols/configuration: `context_compute_hash()` hashes invalid/string-only contexts using `full_name_hash()` over `str/len`, while valid structured contexts hash `user`, `role`, `type`, then MLS range via `mls_range_hash()`.

Dependencies/integration: depends on `context.h`, `mls.h`, and kernel jhash/full-name hash helpers; likely used by SID/context lookup tables or caches where stable context hashing matters.

Risks/study notes: the function relies on the invariant that contexts from different policies never mix; invalid contexts are intentionally hashed differently from valid structured ones, matching `context_equal()` semantics.

## `sources/bpf-next/security/selinux/ss/context.h`
Purpose: defines SELinux internal security-context representation and inline helpers for copying, destroying, comparing, and manipulating MLS portions.

Important symbols/configuration: `struct context` holds `user`, `role`, `type`, optional unmappable string form `str/len`, and `mls_range`; helpers include `context_cpy()`, `context_equal()`, `context_destroy()`, and MLS-specific copy variants (`mls_context_cpy_low/high/glblub`).

Dependencies/integration: depends on `ebitmap.h`, `mls_types.h`, and `security.h`; used throughout SID translation, policy services, MLS computation, and context hashing.

Risks/study notes: a context with `len != 0` is treated as invalid/string-only and bypasses structured equality; copy helpers mix `GFP_ATOMIC` string allocation with ebitmap duplication, so partial-failure cleanup paths are important.

## `sources/bpf-next/security/selinux/ss/ebitmap.c`
Purpose: implements SELinux extensible bitmaps, used for sets like categories, types, roles, and classes.

Important symbols/configuration: node-based sparse bitmap representation with copy, equality, intersection, containment, get/set, destroy, binary read/write, and hashing; optional NetLabel import/export converts between ebitmap and NetLabel category maps; slab cache created in `ebitmap_cache_init()`.

Dependencies/integration: depends on `ebitmap.h`, policy-file I/O helpers, jhash, and optionally NetLabel; this is foundational for MLS categories and many policy symbol sets.

Risks/study notes: `ebitmap_set_bit()` can delete empty nodes and adjust `highbit`, so callers must not retain node pointers across mutation; parsing validates alignment/order/non-empty maps and tears down the whole bitmap on error; import/export errors are normalized to `-ENOMEM` in several paths.

## `sources/bpf-next/security/selinux/ss/ebitmap.h`
Purpose: declares the sparse bitmap data structures, bit-iteration macros, and primitive node operations.

Important symbols/configuration: `EBITMAP_NODE_SIZE` varies by `CONFIG_64BIT`; derived constants define per-node capacity and indexing; inline helpers implement iteration (`ebitmap_for_each_positive_bit`), initialization, and node bit get/set/clear.

Dependencies/integration: includes NetLabel types because the API optionally exposes category-map conversion; heavily used by MLS and policy symbol tables.

Risks/study notes: several helpers assume callers pass valid bit positions and node coverage, enforced with `BUG_ON`; iteration semantics depend on `highbit` and linked-node ordering remaining consistent.

## `sources/bpf-next/security/selinux/ss/hashtab.c`
Purpose: generic ordered hash-table implementation used by SELinux policy databases.

Important symbols/configuration: `hashtab_compute_size()` rounds element hints up to a power of two; `hashtab_init()`, `__hashtab_insert()`, `hashtab_map()`, `hashtab_destroy()`, and `hashtab_duplicate()` provide the lifecycle; debug builds expose distribution stats; slab cache comes from `hashtab_cache_init()`.

Dependencies/integration: depends on `hashtab.h` plus `security.h` for cache init declaration context; policy symbol tables and boolean tables use this as the backing store.

Risks/study notes: ordering within buckets depends on caller-supplied comparator semantics; duplicate-copy cleanup relies on caller-provided `destroy()` for datum ownership, so misuse can leak or double-free.

## `sources/bpf-next/security/selinux/ss/hashtab.h`
Purpose: public internal API for the generic SELinux hashtable.

Important symbols/configuration: `struct hashtab_key_params` carries caller-supplied hash/compare callbacks; inline `hashtab_insert()` and `hashtab_search()` compute bucket index and preserve comparator ordering; `HASHTAB_MAX_NODES` caps element count at `U32_MAX`.

Dependencies/integration: generic enough for multiple policy structures, but tailored to kernel constraints with `cond_resched()` in insert and power-of-two table sizing assumptions.

Risks/study notes: `hashtab_insert()` returns `-EINVAL` if the table was never sized, so initialization order matters; comparator ordering must be total enough for early-break search behavior to be valid.

## `sources/bpf-next/security/selinux/ss/mls.c`
Purpose: implements multi-level security policy logic: context-string encoding/decoding, validity checks, range conversions, transition/default-range computation, user-range setup, and NetLabel MLS import/export.

Important symbols/configuration: `mls_compute_context_len()` and `mls_sid_to_context()` serialize MLS levels/categories; `mls_context_to_sid()` parses MLS suffixes, supports default SID fallback when no MLS field exists, and expands category ranges; `mls_compute_sid()` applies range transition rules or class default-range policy; NetLabel helpers map low MLS level/category to packet labels when enabled.

Dependencies/integration: depends on `sidtab`, `policydb`, `services`, `ebitmap`, and NetLabel; this is the MLS-specific half of SID<->context conversion and label derivation used by the security server.

Risks/study notes: parsing mutates the input string in place; many paths assume policy read locking around sidtab/policy access; category range expansion can allocate many bits; `mls_setup_user_range()` has nuanced dominance/between logic that is easy to get wrong during changes.

## `sources/bpf-next/security/selinux/ss/mls.h`
Purpose: declares MLS operations and the MLS-range hash helper.

Important symbols/configuration: exposes validation, parse/format, conversion, transition, user-range setup, and NetLabel helpers; `mls_range_hash()` combines sensitivities and both category bitmaps with jhash.

Dependencies/integration: depends on `context.h`, `ebitmap.h`, and `policydb.h`; imported anywhere SELinux needs to manipulate the MLS dimension of a context.

Risks/study notes: config-off stubs for NetLabel return `-ENOMEM`, so callers must not confuse “feature disabled” with allocation failure unless they intentionally normalize both cases.

## `sources/bpf-next/security/selinux/ss/mls_types.h`
Purpose: defines the fundamental MLS level/range structures and basic dominance/comparison macros.

Important symbols/configuration: `struct mls_level` is a sensitivity plus category bitmap; `struct mls_range` holds low/high levels; helpers/macros implement equality, dominance, incomparability, “between,” and range containment.

Dependencies/integration: depends on `security.h` and `ebitmap.h`; used by `context`, `mls`, and likely constraint evaluation code.

Risks/study notes: the macros encode the subsystem’s dominance direction conventions, so consumers must read them carefully; because they are macros/inlines over ebits, misuse can be subtle rather than type-checked.
