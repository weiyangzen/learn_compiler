## `sources/bpf-next/include/linux/ceph/ceph_features.h`
Purpose: central Ceph feature-bit registry for protocol negotiation, with incarnation markers (`CEPH_FEATURE_INCARNATION_*`) to safely reuse bits across major releases. Key symbols are `DEFINE_CEPH_FEATURE*`, `CEPH_HAVE_FEATURE`, and the default masks (`CEPH_FEATURES_SUPPORTED_DEFAULT`, `...REQUIRED_DEFAULT`); integration role is to let client/server code advertise and test compatible wire features, with major risk around overlapping/reused bits, retired/deprecated aliases, and maintenance errors like the visible `LUNINOUS` typo.

## `sources/bpf-next/include/linux/ceph/ceph_frag.h`
Purpose: encode and manipulate Ceph directory “frags”, a masked subset of a 24-bit logical value space packed with an 8-bit prefix length into `__u32`. Important helpers are `ceph_frag_make`, `ceph_frag_mask`, `ceph_frag_contains_value`, `ceph_frag_make_child`, `ceph_frag_next`, plus external `ceph_frag_compare`; it integrates with directory fragmentation/routing logic, and study should focus on bit packing, left/rightmost semantics, and implicit assumptions like valid `b <= 24`.

## `sources/bpf-next/include/linux/ceph/ceph_fs.h`
Purpose: the main CephFS protocol ABI header shared across kernel and userspace, defining message types, protocol versions, mount/session/request/reply structs, inode/layout records, caps, snaps, leases, quotas, and op constants. It depends on `msgr.h` and `rados.h`, integrates all higher-level CephFS message encoding/decoding and capability state machines, and carries high ABI risk because many structs are `packed`, little-endian, versioned (`ceph_mds_request_head`), and partially backward-compatible via legacy/ext unions.

## `sources/bpf-next/include/linux/ceph/ceph_hash.h`
Purpose: declare Ceph string-hash algorithm IDs and hash entry points used for directory layout and name distribution. Important symbols are `CEPH_STR_HASH_LINUX`, `CEPH_STR_HASH_RJENKINS`, `ceph_str_hash*`, and `ceph_str_hash_name`; integration role is low-level name hashing for CephFS metadata, with risk limited to mismatched hash-type selection across producers/consumers.

## `sources/bpf-next/include/linux/ceph/cls_lock_client.h`
Purpose: client-side interface for Ceph OSD class lock operations (`lock`, `unlock`, `break_lock`, `set_cookie`, `lock_info`, `assert_locked`). It depends on `osd_client.h` types like `ceph_osd_client`, `ceph_object_id`, `ceph_object_locator`, and `ceph_osd_request`; integration is via class-method OSD requests, and study should focus on locker identity structs (`ceph_locker*`) plus ownership/lifetime of returned strings and locker arrays.

## `sources/bpf-next/include/linux/ceph/debugfs.h`
Purpose: tiny debugfs lifecycle API for libceph/client debug exposure. It depends on `ceph/types.h`, integrates with optional `CONFIG_DEBUG_FS` instrumentation, and the main risk is simply that callers must pair init/cleanup correctly around client lifetime.

## `sources/bpf-next/include/linux/ceph/decode.h`
Purpose: core safe/unsafe Ceph wire-format decode/encode helpers for integers, strings, timespecs, addresses, and versioned encoding blocks. Key pieces are `ceph_decode_*`, `ceph_encode_*`, `ceph_has_room`, `ceph_extract_encoded_string`, `ceph_start_encoding`, `ceph_start_decoding`, and banner-address conversion helpers; this header is foundational to all Ceph protocol parsing, with risks around pointer arithmetic, end-bound checking, allocation failure paths, and 2106 overflow noted in `ceph_decode_timespec64`.

## `sources/bpf-next/include/linux/ceph/libceph.h`
Purpose: top-level libceph client API and shared kernel-side infrastructure, defining mount options, `ceph_options`, `ceph_client`, snap contexts, RB-tree helper macros, caches, and client/session/pagevec entry points. It depends broadly on Ceph messenger/monitor/OSD/fs headers plus core kernel MM/fs types, integrates as the common substrate for CephFS/RBD-like users, and risks cluster around shared-client option comparison, feature negotiation fields, and macro-generated RB helpers that assume strict node lifetime discipline.

## `sources/bpf-next/include/linux/ceph/messenger.h`
Purpose: transport-layer API and state model for Ceph messenger v1/v2, covering connection callbacks, message/data representations, cursor iteration, connection states/flags, v1/v2 protocol scratch state, and send/recv entry points. Dependencies span crypto, net, workqueues, buffer/pagelist/page/bio/iov types; integration role is the core wire transport under mon/osd/mds clients, and study should emphasize callback contracts, `ceph_msg_data_cursor`, dual-protocol union layout, and concurrency risks around queued messages, socket state, CRC/signing, and sparse reads.

## `sources/bpf-next/include/linux/ceph/mon_client.h`
Purpose: monitor-client state and request API for monmap handling, subscriptions, auth/session tracking, and generic monitor RPCs like `statfs` and `get_version`. Key structs are `ceph_monmap`, `ceph_mon_request`, `ceph_mon_generic_request`, and `ceph_mon_client`; it depends on `messenger.h`, integrates as the cluster-control plane for obtaining maps/auth, and risks center on delayed retry logic, RB-tree tracking by TID, and synchronization between hunting/auth/subscription renewal.

## `sources/bpf-next/include/linux/ceph/msgpool.h`
Purpose: message preallocation pool interface to avoid OOM during receive/send of known message shapes. Important symbols are `struct ceph_msgpool`, `ceph_msgpool_init/get/put/destroy`; it integrates beneath messenger/OSD clients for bounded allocations, with main study point being the distinction between configured message shape (`type`, `front_len`, `max_data_items`) and actual get-time overrides.

## `sources/bpf-next/include/linux/ceph/msgr.h`
Purpose: wire-ABI definitions for Ceph messenger banners, features, entity names/addresses, tags, connect messages, headers, footers, priorities, and OSD/mon transport constants. It integrates directly with `messenger.h` and on-wire encoding, with notable risks around packed little-endian structs, version drift between `ceph_msg_header_old/header/header2`, and feature negotiation split between v1 and msgr2.

## `sources/bpf-next/include/linux/ceph/osd_client.h`
Purpose: OSD data path API and state for requests, lingering watches/notifies, per-OSD connections, sparse-read handling, object targeting, request op descriptions, and helper builders. It depends on `osdmap.h`, `messenger.h`, `auth.h`, `pagelist.h`, and many MM/block types; integration is the core RADOS I/O client, and study should focus on `ceph_osd_request`, flexible-array `r_ops`, target remapping state, linger/watch lifecycle, and the many data-attachment helpers that must stay consistent with wire op encoding.

## `sources/bpf-next/include/linux/ceph/osdmap.h`
Purpose: model the cluster OSD map, PG/SPG identities, pool metadata, object locators/IDs, CRUSH-locality helpers, placement mappings, and decode/apply APIs. It depends on `decode.h`, `types.h`, and CRUSH headers, integrates as the placement/routing layer used by OSD clients, and risks are high around map epoch transitions, inline-vs-heap object-id storage, RB-tree ownership for temp/upmap structures, and correct handling of replicated vs EC pool behavior.

## `sources/bpf-next/include/linux/ceph/pagelist.h`
Purpose: append-only page-backed buffer abstraction used for building Ceph payloads without linear reallocations. Important symbols are `struct ceph_pagelist`, append/reserve/free APIs, and inline integer/string encoders; it integrates with messenger/OSD request construction, and study should focus on page ownership/free-list behavior and the fact that encoding helpers append little-endian binary directly.

## `sources/bpf-next/include/linux/ceph/rados.h`
Purpose: core RADOS shared types/constants: FSID, snap IDs, timespec, PG/object layout, eversion, OSD state/map flags, OSD op opcode definitions, op flags, xattr/watch/copy-from enums, and wire `ceph_osd_op`. It depends only on `msgr.h`, integrates as the storage-layer ABI beneath both OSD map and client request code, and carries significant compatibility risk because helper predicates encode semantic exceptions (notably `CALL` read-bit special case) on top of raw opcode bitfields.

## `sources/bpf-next/include/linux/ceph/string_table.h`
Purpose: interned/refcounted string object API for shared Ceph strings such as namespaces. Key symbols are `struct ceph_string`, `ceph_find_or_create_string`, `ceph_put/get_string`, `ceph_compare_string`, and `ceph_try_get_string`; it integrates with RCU-protected shared string tables, and risks are refcount/RCU lifetime bugs plus length-sensitive comparisons that intentionally allow embedded NUL semantics.

## `sources/bpf-next/include/linux/ceph/striper.h`
Purpose: file-layout striping helpers mapping file offsets/ranges to object extents and back. Important APIs are `ceph_calc_file_object_mapping`, `ceph_file_to_extents`, `ceph_iterate_extents`, `ceph_extent_to_file`, and `ceph_get_num_objects`; it depends on `ceph_file_layout`, integrates between CephFS/RBD logical I/O and object I/O submission, and study should emphasize callback-driven extent generation and list ownership for `ceph_object_extent`.

## `sources/bpf-next/include/linux/ceph/types.h`
Purpose: umbrella Ceph type header that pulls in networking/basic CephFS frag/hash definitions and adds small shared structs like `ceph_vino` and `ceph_cap_reservation`. Integration role is mostly type aggregation for consumers that need common Ceph primitives, and the main study note is that including it also drags in `ceph_fs.h`, `ceph_frag.h`, and `ceph_hash.h`.

## `sources/bpf-next/include/linux/cfag12864b.h`
Purpose: public header for a CFAG12864B LCD driver, exposing geometry constants, a global framebuffer pointer, and simple enable/disable/init-status functions. It integrates as a very small device-driver ABI, and risk is mainly global-state coupling via `cfag12864b_buffer` and usage protocol implied by enable/disable comments.

## `sources/bpf-next/include/linux/cfi.h`
Purpose: kernel-facing Clang CFI support API, exposing failure reporting, function-hash extraction, BPF type hashes, optional trap detection, and module finalization hooks gated by config. Dependencies include `asm/cfi.h` and module/bug infrastructure; integration is security-hardening and BPF/module runtime validation, with study notes around `CONFIG_CFI` / `CONFIG_ARCH_USES_CFI_TRAPS` / `CONFIG_MODULES` feature gates and the default 4-byte prefix assumption in `cfi_get_offset`.

## `sources/bpf-next/include/linux/cfi_types.h`
Purpose: assembly/C helpers for emitting or referencing KCFI type identifiers, including typed symbol entry macros for assembly and `DEFINE_CFI_TYPE` for exporting a function’s type hash as data. Integration role is low-level binary/toolchain support for indirect-call verification, and risk is mostly build/toolchain sensitivity because behavior depends heavily on `CONFIG_CFI`, assembler context, and compiler-emitted `__kcfi_typeid_*` symbols.

## `sources/bpf-next/include/linux/cgroup-defs.h`
Purpose: foundational cgroup type definitions for both v1/v2 internals: subsystem IDs, flags, core structs (`cgroup`, `cgroup_root`, `cgroup_subsys_state`, `css_set`, `cftype`, `cgroup_subsys`), rstat/freezer helpers, and socket-cgroup data. It depends on a large slice of scheduler, RCU, kernfs-adjacent, BPF, and PSI infrastructure; integration role is the structural backbone of cgroup core, and study should focus on config-gated shape changes, lifetime rules documented inline, and the many counters/lists that require strict locking/RCU discipline.

## `sources/bpf-next/include/linux/cgroup.h`
Purpose: main public cgroup core API layered atop `cgroup-defs.h`, providing globals, iteration helpers/macros, reference helpers, task/css/cgroup accessors, stats/accounting hooks, freezer hooks, namespace/path helpers, and no-op stubs when `CONFIG_CGROUPS` is off. It integrates with nearly every subsystem touching task containment or resource accounting, and risks center on subtle synchronization rules spelled out in comments/macros (`task_css_set_check`, RCU vs `cgroup_mutex`, descendant iteration guarantees).

## `sources/bpf-next/include/linux/cgroup_api.h`
Purpose: compatibility/convenience shim that simply includes `cgroup.h`. Integration role is header indirection only, with no independent logic or risk beyond include layering.

## `sources/bpf-next/include/linux/cgroup_dmem.h`
Purpose: cgroup accounting API for device memory regions, exposing region registration, charge/uncharge, eviction-value testing, and pool-state lifetime handling. It is heavily config-gated by `CONFIG_CGROUP_DMEM`, integrating as an optional resource controller interface; study should note the stubbed success/NULL behavior in the disabled case because callers must tolerate accounting being compiled out.

## `sources/bpf-next/include/linux/cgroup_namespace.h`
Purpose: cgroup namespace type and lifecycle API, defining `struct cgroup_namespace`, copy/free/get/put helpers, and namespace-relative path resolution. It integrates with namespace and cgroup core, and the main risk/study area is config-dependent semantics: with `!CONFIG_CGROUPS`, copy becomes pass-through and ref helpers become no-ops.

## `sources/bpf-next/include/linux/cgroup_rdma.h`
Purpose: RDMA-specific cgroup controller interface for device registration and per-resource charge/uncharge. Important symbols are `enum rdmacg_resource_type`, `struct rdma_cgroup`, `struct rdmacg_device`, and the register/charge APIs; integration is with RDMA/IB stacks under `CONFIG_CGROUP_RDMA`, and disabled builds expose no stubs except type/enum visibility, so callers must be config-aware.

## `sources/bpf-next/include/linux/cgroup_refcnt.h`
Purpose: inline implementation of css reference-count helpers used when debug refcounting is not enabled. It depends on the calling header to define `CGROUP_REF_FN_ATTRS/EXPORT`, integrates directly into `cgroup.h`, and study should note that `CSS_NO_REF` short-circuits all operations, making lifetime behavior subsystem-dependent.

## `sources/bpf-next/include/linux/cgroup_subsys.h`
Purpose: manifest of registered cgroup subsystems generated via repeated `SUBSYS()` expansion under config guards. Integration role is enum/global/static-key generation elsewhere, and the main study note is that ordering here defines subsystem IDs and thus affects array indexing across cgroup core.

## `sources/bpf-next/include/linux/circ_buf.h`
Purpose: minimal power-of-two circular-buffer helper macros for count/space calculations and end-of-buffer chunk sizing. Integration is generic kernel utility code, and risk is that the macros assume `size` is a power of two and intentionally reserve one slot to distinguish full from empty.

## `sources/bpf-next/include/linux/cleanup.h`
Purpose: macro framework for scope-based cleanup, resource ownership transfer, and lock guards using compiler `cleanup` attributes, including `DEFINE_FREE`, `DEFINE_CLASS`, `DEFINE_GUARD`, `ACQUIRE`, and typed lock-guard variants. It integrates as generic kernel ergonomics for structured unwinding, and study should focus on the extensive inline documentation: cleanup order is reverse declaration order, mixing with `goto` is discouraged, and conditional-guard/error-pointer tricks make this header powerful but macro-dense and easy to misuse.
