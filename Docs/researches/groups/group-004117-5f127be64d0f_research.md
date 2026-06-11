## `sources/bpf-next/net/netlabel/netlabel_calipso.c`
- Purpose: Generic Netlink control plane for NetLabel CALIPSO plus a wrapper layer that dispatches all CALIPSO engine operations through a registered `netlbl_calipso_ops` table.
- Important symbols: `netlbl_calipso_ops_register()`, `netlbl_calipso_add()/list()/listall()/remove()`, `netlbl_calipso_gnl_family`, `calipso_genl_policy`, and the wrapper APIs `calipso_doi_add/getdef/putdef/remove/walk`, `calipso_sock_*`, `calipso_req_*`, `calipso_skbuff_*`, `calipso_cache_*`.
- Dependencies: Generic Netlink, `netlabel_domainhash` for removing domain mappings before DOI deletion, `netlabel_mgmt_protocount`, and an out-of-file CALIPSO engine that installs `calipso_ops`.
- Integration role: user space can add/remove/list CALIPSO DOI definitions here; the rest of NetLabel uses the wrapper functions instead of calling engine internals directly.
- Risks: this file only handles `CALIPSO_MAP_PASS` in `netlbl_calipso_add()`, so other mapping types are unsupported here; if `calipso_ops` is unset, most wrappers fail with `-ENOMSG` and add returns `-EOPNOTSUPP`; correctness depends on the registered ops honoring refcounting and concurrency contracts.
- Study notes: the file is mostly an indirection boundary. The real packet/DOI logic is intentionally externalized behind `netlbl_calipso_ops`.

## `sources/bpf-next/net/netlabel/netlabel_calipso.h`
- Purpose: public internal header for CALIPSO NetLabel commands, attributes, and wrapper API declarations.
- Important symbols: command enums `NLBL_CALIPSO_C_*`, attribute enums `NLBL_CALIPSO_A_*`, `NLBL_CALIPSO_A_MAX`, and declarations for DOI/socket/request/skbuff/cache helpers.
- Dependencies: `net/netlabel.h`, `net/calipso.h`; `netlbl_calipso_genl_init()` is compiled to a stub returning `0` when `CONFIG_IPV6` is disabled.
- Integration role: defines the Netlink ABI used by `netlabel_calipso.c` and exposes the CALIPSO wrapper surface used by `netlabel_kapi.c` and domain-hash teardown paths.
- Risks: ABI comments state only DOI and mapping type are carried for LIST/LISTALL; feature availability is compile-time gated by IPv6.
- Study notes: this is the contract file for both the Generic Netlink family and the internal CALIPSO shim layer.

## `sources/bpf-next/net/netlabel/netlabel_cipso_v4.c`
- Purpose: Generic Netlink control plane for CIPSOv4 DOI definitions and mappings.
- Important symbols: `netlbl_cipsov4_add_common()` parses DOI plus tag list; `netlbl_cipsov4_add_std()/add_pass()/add_local()` build `struct cipso_v4_doi` for `CIPSO_V4_MAP_TRANS/PASS/LOCAL`; `netlbl_cipsov4_list()` serializes a DOI back to Netlink; `netlbl_cipsov4_remove()` removes dependent domain mappings before deleting the DOI.
- Dependencies: `net/cipso_ipv4.h` engine APIs such as `cipso_v4_doi_add/getdef/putdef/remove/walk`, `netlabel_domainhash`, Generic Netlink, and `netlabel_mgmt_protocount`.
- Integration role: this is the IPv4 labeled-protocol configuration endpoint registered by `netlbl_cipsov4_genl_init()`.
- Risks: nested Netlink parsing is dense and allocation-heavy; `netlbl_cipsov4_list()` uses a retry loop with a hardcoded growth cap of `4x`, so very large replies can still fail; transition-map creation depends on well-formed level/category pairs and manually sizes arrays from max seen indices.
- Study notes: the file translates nested Netlink data into the bidirectional lookup arrays used by the CIPSO engine, including inverse `local` and `cipso` tables for levels and categories.

## `sources/bpf-next/net/netlabel/netlabel_cipso_v4.h`
- Purpose: header describing the CIPSOv4 Generic Netlink ABI and init entrypoint.
- Important symbols: command enums `NLBL_CIPSOV4_C_*`, attribute enums `NLBL_CIPSOV4_A_*`, `NLBL_CIPSOV4_A_MAX`, `netlbl_cipsov4_genl_init()`.
- Dependencies: `net/netlabel.h`; the comments define expected nesting for tags, level mappings, and category mappings.
- Integration role: shared protocol description for user-kernel Netlink messages handled in `netlabel_cipso_v4.c`.
- Risks: comments mark `NLBL_CIPSOV4_A_MLSCATLST` as required for transition mappings, while the implementation allows it to be absent; consumers should trust code over comments when auditing behavior.
- Study notes: the attribute layout is richer than CALIPSO because CIPSO transition DOIs encode tag ordering and MLS level/category translation tables.

## `sources/bpf-next/net/netlabel/netlabel_domainhash.c`
- Purpose: central RCU-protected domain-to-labeling-policy map used to choose labeled vs unlabeled handling by domain and optionally by address family/address selector.
- Important symbols: `struct netlbl_domhsh_tbl`, globals `netlbl_domhsh`, `netlbl_domhsh_def_ipv4`, `netlbl_domhsh_def_ipv6`; lookup helpers `netlbl_domhsh_search()` / `_def()`; mutation APIs `netlbl_domhsh_add()`, `netlbl_domhsh_remove_entry()`, `netlbl_domhsh_remove[_af4/_af6]()`, `netlbl_domhsh_walk()`.
- Dependencies: address-list helpers from `netlabel_addrlist.h`, DOI ref APIs from CIPSO/CALIPSO, audit helpers, spinlock + RCU, and AF-specific list search/remove primitives.
- Integration role: all higher-level configuration and runtime labeling decisions in `netlabel_kapi.c`, `netlabel_mgmt.c`, and protocol teardown paths flow through this table.
- Risks: default `AF_UNSPEC` insertion for unlabeled clones a separate IPv6 default entry; address-selector merges move selector nodes from a temporary entry into an existing one; remove-by-address uses `synchronize_rcu()` and manual frees, which is safe but expensive.
- Study notes: validation is strict about legal `(family, type)` combinations, and reference release of attached DOI objects happens on removal, not on add.

## `sources/bpf-next/net/netlabel/netlabel_domainhash.h`
- Purpose: type and API declarations for the NetLabel domain hash.
- Important symbols: `NETLBL_DOMHSH_BITSIZE`, `struct netlbl_dommap_def`, `struct netlbl_domaddr4_map`, `struct netlbl_domaddr6_map`, `struct netlbl_dom_map`, lookup/removal/walk prototypes, and container helpers `netlbl_domhsh_addr4_entry()` / `_addr6_entry()`.
- Dependencies: `netlabel_addrlist.h` plus forward-visible CIPSO/CALIPSO DOI pointer usage via unions.
- Integration role: shared internal schema for domain mappings used across config, runtime KAPI, management Netlink, and teardown code.
- Risks: `def` is a tagged union keyed by `type`; misuse without checking `type` would be unsafe. The header exposes both direct mappings and address-selector subentries, so callers must understand which layer they are operating on.
- Study notes: `struct netlbl_dom_map` stores `domain`, `family`, `valid`, list linkage, and an RCU head, reflecting the table’s concurrent read-mostly design.

## `sources/bpf-next/net/netlabel/netlabel_kapi.c`
- Purpose: kernel-facing NetLabel API: configuration helpers, runtime labeling/lookup hooks, category bitmap utilities, and subsystem initialization.
- Important symbols: config APIs `netlbl_cfg_*`; runtime hooks `netlbl_enabled()`, `netlbl_sock_setattr/getattr/delattr()`, `netlbl_conn_setattr()`, `netlbl_req_setattr()`, `netlbl_skbuff_setattr/getattr/err()`, `netlbl_cache_*`; category helpers `netlbl_catmap_*`; `netlbl_init()` as `subsys_initcall`.
- Dependencies: domain hash, unlabeled hash, CIPSO/CALIPSO engines, IP/IPv6 header accessors, audit, atomic protocol counter.
- Integration role: this is the main internal facade consumed by LSM/network code to configure mappings and attach or interpret wire labels at socket/request/skbuff boundaries.
- Risks: many paths return `-ENOENT` when no domain mapping exists, so policy completeness matters; address-selector domain entries cause `netlbl_sock_setattr()` to return `-EDESTADDRREQ` because a destination-specific choice is required; CALIPSO code is heavily `CONFIG_IPV6`-guarded.
- Study notes: `netlbl_enabled()` is purely derived from `netlabel_mgmt_protocount`; initialization logs supported protocols, sets up hashes/Netlink, and installs a default unlabeled-allow policy.

## `sources/bpf-next/net/netlabel/netlabel_mgmt.c`
- Purpose: Generic Netlink management family for adding/removing/listing domain mappings and querying supported protocols/version.
- Important symbols: global `atomic_t netlabel_mgmt_protocount`; `netlbl_mgmt_add_common()` builds `struct netlbl_dom_map` from Netlink attrs; `netlbl_mgmt_listentry()` serializes mappings; command handlers `add/remove/listall/adddef/removedef/listdef/protocols/version`; `netlbl_mgmt_gnl_family`.
- Dependencies: domain hash, CIPSO/CALIPSO DOI lookup/ref APIs, Generic Netlink, audit plumbing.
- Integration role: user-space administration entrypoint for domain-policy configuration, separate from protocol-specific DOI families.
- Risks: `netlbl_mgmt_add_common()` mutates `entry->def.type` to `NETLBL_NLTYPE_ADDRSELECT` after using the original protocol to populate selector subentries; family/address validation rejects mixed IPv4/IPv6 selector input; resource cleanup must release DOI refs on all error paths.
- Study notes: `PROTOCOLS` enumerates compiled-in protocol families rather than current configuration state, while `netlbl_enabled()` elsewhere reflects configured state via `netlabel_mgmt_protocount`.

## `sources/bpf-next/net/netlabel/netlabel_mgmt.h`
- Purpose: header documenting the management Netlink ABI and exposing the management family init function plus protocol-count global.
- Important symbols: command enums `NLBL_MGMT_C_*`, attribute enums `NLBL_MGMT_A_*`, `NLBL_MGMT_A_MAX`, `netlbl_mgmt_genl_init()`, `extern atomic_t netlabel_mgmt_protocount`.
- Dependencies: `net/netlabel.h`, `linux/atomic.h`.
- Integration role: shared ABI contract for `netlabel_mgmt.c` and any code that inspects the configured-protocol counter.
- Risks: comments describe selector payload structure but the actual validation/serialization rules live in `netlabel_mgmt.c`; CALIPSO-specific DOI attribute `NLBL_MGMT_A_CLPDOI` only matters under IPv6-enabled builds.
- Study notes: this file frames management as domain mapping administration, distinct from protocol DOI definition management.

## `sources/bpf-next/net/netlabel/netlabel_unlabeled.c`
- Purpose: fallback policy for unlabeled traffic, including static per-interface/per-prefix secid mappings, accept/drop behavior, Generic Netlink administration, and device-notifier cleanup.
- Important symbols: unlabeled hash types `netlbl_unlhsh_tbl`, `netlbl_unlhsh_iface`, `netlbl_unlhsh_addr4/6`; globals `netlbl_unlhsh`, `netlbl_unlhsh_def`, `netlabel_unlabel_acceptflg`; hash/mutation helpers `netlbl_unlhsh_add/remove`; packet lookup `netlbl_unlabel_getattr()`; default boot config `netlbl_unlabel_defconf()`.
- Dependencies: RCU/spinlocks, address-list helpers, netdevice notifier, security secctx<->secid conversion, Generic Netlink, `netlabel_mgmt_protocount`.
- Integration role: provides fallback secattrs for incoming unlabeled packets and the userspace API for configuring those mappings and the global accept flag.
- Risks: `netlbl_unlhsh_add_addr6()` returns `0` even if `netlbl_af6list_add()` fails, which looks like a visible bug because the stored `ret_val` is ignored; code explicitly uses `init_net` only; device cleanup keys off `NETDEV_DOWN`, potentially earlier than unregister.
- Study notes: matching is interface-first, then longest-prefix-style address-list search. If no static match exists, `netlabel_unlabel_acceptflg` determines whether unlabeled packets are tolerated.

## `sources/bpf-next/net/netlabel/netlabel_unlabeled.h`
- Purpose: header for the unlabeled Generic Netlink ABI and internal unlabeled-hash APIs.
- Important symbols: command enums `NLBL_UNLABEL_C_*`, attribute enums `NLBL_UNLABEL_A_*`, `NETLBL_UNLHSH_BITSIZE`, `netlbl_unlabel_init()`, `netlbl_unlhsh_add/remove()`, `netlbl_unlabel_getattr()`, `netlbl_unlabel_defconf()`.
- Dependencies: `net/netlabel.h`.
- Integration role: common contract for the unlabeled admin plane and fallback-label runtime path.
- Risks: the ABI uses raw binary security context blobs in `NLBL_UNLABEL_A_SECCTX`; correctness depends on LSM conversions in the `.c` file.
- Study notes: this subsystem is about incoming unlabeled traffic, not outgoing domain-to-protocol selection.

## `sources/bpf-next/net/netlabel/netlabel_user.c`
- Purpose: top-level Generic Netlink registration glue for NetLabel families plus shared audit-buffer setup.
- Important symbols: `netlbl_netlink_init()`, which registers management, CIPSOv4, CALIPSO, then unlabeled families; `netlbl_audit_start_common()`, which formats common audit fields.
- Dependencies: management/unlabeled/CIPSO/CALIPSO family init functions, audit subsystem, LSM subject-context helpers.
- Integration role: one small bootstrap point used during NetLabel initialization, and one shared audit utility used across subsystem components.
- Risks: family registration is sequential and aborts on first failure; there is no rollback in this file.
- Study notes: audit messages always include `auid`, `ses`, and subject context when auditing is enabled.

## `sources/bpf-next/net/netlabel/netlabel_user.h`
- Purpose: small shared header for Netlink/audit helpers.
- Important symbols: inline `netlbl_netlink_auditinfo()` populates `struct netlbl_audit` from current task state; declarations for `netlbl_netlink_init()` and `netlbl_audit_start_common()`.
- Dependencies: audit APIs, Generic Netlink headers, `net/netlabel.h`.
- Integration role: common include for NetLabel Netlink handlers that need caller audit metadata or bootstrap declarations.
- Risks: none beyond relying on current-task audit/LSM context at message handling time.
- Study notes: this header is intentionally thin; most user-interface ABI detail lives in the per-family headers.

## `sources/bpf-next/net/netlink/Kconfig`
- Purpose: Kconfig entry for optional Netlink socket diagnostics support.
- Important symbols/configuration: `config NETLINK_DIAG`, `tristate`, default `n`.
- Dependencies: none shown beyond normal Kconfig mechanics.
- Integration role: enables building the diagnostic interface used by tools like `ss`; unrelated to NetLabel logic but part of the surrounding Netlink subsystem.
- Risks: none apparent; small build-time feature toggle.
- Study notes: this file exposes only one option in the provided subset.

## `sources/bpf-next/net/netlink/Makefile`
- Purpose: build rules for the core netlink subsystem objects in this directory.
- Important symbols/configuration: unconditional `obj-y := af_netlink.o genetlink.o policy.o`; conditional `obj-$(CONFIG_NETLINK_DIAG) += netlink_diag.o` with `netlink_diag-y := diag.o`.
- Dependencies: `CONFIG_NETLINK_DIAG` from `Kconfig`.
- Integration role: ensures Generic Netlink support is always built here, which NetLabel’s Generic Netlink families depend on.
- Risks: none in the shown fragment; it is straightforward build wiring.
- Study notes: the Makefile confirms `genetlink.o` is core, not optional, for this tree subset.
