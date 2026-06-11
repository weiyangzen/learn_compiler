## `sources/bpf-next/net/ceph/osd_client.c`
Purpose: core libceph OSD client engine. It builds OSD requests/messages, maps objects to PG/OSD targets, maintains live OSD sessions, resends on map/connection changes, handles replies/backoff/watch-notify, and owns request/linger lifecycles.

Important symbols/configuration: `ceph_osdc_alloc_request`, `ceph_osdc_alloc_messages`, `ceph_osdc_new_request`, `osd_req_op_*` initializers, `calc_target`, `send_request`, `handle_reply`, `ceph_osdc_handle_map`, linger/watch helpers, backoff decoding, sparse-read state machine, and `osd_con_ops`. `CONFIG_BLOCK` gates BIO support. Memory paths split between slab, flex alloc, mempool, and message pools.

Dependencies: heavy use of Ceph protocol/helpers from `osdmap`, messenger/auth/decode, pagelist/pagevec, string refs, and striper layout mapping. Integrates with monitor subscriptions via `ceph_monc_*`, authentication via `ceph_auth_*`, and messenger callbacks through `struct ceph_connection_operations`.

Integration role: this is the transport/control-plane bridge between higher Ceph clients and OSD daemons. It translates logical object/file ops into encoded `MOSDOp` traffic, tracks in-flight work per OSD, reacts to `OSD_MAP`, `OSD_BACKOFF`, `WATCH_NOTIFY`, and enforces cluster state like FULL/PAUSE/barrier semantics.

Risks: locking is intricate (`osdc->lock`, `osd->lock`, request rbtrees, linger mutexes) and correctness depends on exact ordering; resend/redirect/retry logic is stateful and easy to regress; message sizing/encoding must stay aligned with protocol versions; sparse-read and backoff paths have nontrivial ownership transfer; many `BUG_ON/WARN_ON` checks imply invariant-sensitive code rather than graceful recovery.

Study notes: follow the request lifecycle first (`alloc -> op init -> alloc_messages -> start/submit -> send -> reply/abort -> finish/release`). Then study target calculation (`calc_target`) together with `osdmap.c`, and only after that review linger/watch/backoff and sparse-read receive handling.

## `sources/bpf-next/net/ceph/osdmap.c`
Purpose: decode full/incremental OSD maps, manage CRUSH topology/pool metadata, and compute object/PG to up/acting OSD mappings.

Important symbols/configuration: CRUSH decode helpers, `ceph_osdmap_alloc/destroy`, `ceph_osdmap_decode`, `osdmap_apply_incremental`, `decode_pool`, `decode_new_up_state_weight`, `ceph_pg_pool_by_id`, `__ceph_object_locator_to_pg`, `ceph_pg_to_up_acting_osds`, `ceph_pg_to_primary_shard`, `ceph_is_new_interval`, and CRUSH locality helpers. Workspace pooling (`workspace_manager`) amortizes CRUSH scratch allocation.

Dependencies: Ceph decode helpers, CRUSH hash/mapper, libceph string helpers, and rbtrees for pools/temp mappings/upmaps/CRUSH names. It feeds mapping decisions directly into `osd_client.c`.

Integration role: authoritative local view of cluster layout. `osd_client.c` uses it for pool existence/full checks, object->PG translation, acting/up sets, resend decisions, read-localization, and split detection.

Risks: decoding accepts many protocol versions and conditionally skips legacy/new fields, so compatibility bugs are easy; incremental application ordering matters (`new_weight`, then `new_state`, then `new_up_client`); upmap/temp/primary-affinity layers stack on top of CRUSH and can subtly change primary/replica selection.

Study notes: read in three passes: map decode/update pipeline, PG/pool/object mapping, then CRUSH locality/primary-affinity. `ceph_pg_to_up_acting_osds` is the key mapping endpoint used by the client.

## `sources/bpf-next/net/ceph/pagelist.c`
Purpose: append-only paged buffer builder used for Ceph message payloads and encoded request bodies.

Important symbols/configuration: `ceph_pagelist_alloc`, `ceph_pagelist_append`, `ceph_pagelist_reserve`, `ceph_pagelist_free_reserve`, `ceph_pagelist_release`, and the internal tail-page mapping/unmapping logic. The struct tracks active pages, reserved free pages, current byte length, and remaining room.

Dependencies: Linux page allocation/highmem mapping and Ceph callers that treat pagelists as message data sources, notably OSD class/xattr/watch payload setup in `osd_client.c`.

Integration role: lightweight payload staging abstraction for variable-length encoded buffers when a flat kmalloc buffer is undesirable.

Risks: `ceph_pagelist_append` assumes a mapped tail exists when appending into current room, so callers rely on prior page allocation via `ceph_pagelist_addpage`; highmem `kmap/kunmap` lifetime is manual; reserve/free-reserve split means ownership/reference handling matters.

Study notes: small file; focus on how append advances `length/room` and how reserved pages avoid allocation during encoding.

## `sources/bpf-next/net/ceph/pagevec.c`
Purpose: utilities for arrays of `struct page *` used as data buffers.

Important symbols/configuration: `ceph_alloc_page_vector`, `ceph_release_page_vector`, `ceph_put_page_vector`, `ceph_copy_from_page_vector`, and `ceph_zero_page_vector_range`.

Dependencies: basic kernel page APIs; consumed by OSD request/reply setup in `osd_client.c` and notify/list-watchers paths.

Integration role: shared buffer-management layer for Ceph network/file data movement, distinct from pagelist because it manages explicit page arrays rather than append-only page chains.

Risks: ownership API is split between “put” and “release” semantics; partial allocation failure handling must match caller expectations; copy/zero helpers assume contiguous logical addressing across page array indices.

Study notes: treat this as the low-level page-buffer toolbox underpinning several `CEPH_OSD_DATA_TYPE_PAGES` paths.

## `sources/bpf-next/net/ceph/snapshot.c`
Purpose: minimal reference-counted snapshot context allocation and lifetime management.

Important symbols/configuration: `ceph_create_snap_context`, `ceph_get_snap_context`, `ceph_put_snap_context`.

Dependencies: only libceph types/refcounting; used by OSD request allocation to carry snapshot sequencing and snap lists into encoded requests.

Integration role: simple shared object passed through request construction and released in request teardown.

Risks: very small surface; main concern is correct ref ownership by callers.

Study notes: this file is purely lifetime plumbing, not snapshot semantics.

## `sources/bpf-next/net/ceph/string_table.c`
Purpose: global deduplicating string intern table for `struct ceph_string`, protected by a spinlock and indexed by rbtree.

Important symbols/configuration: `ceph_find_or_create_string`, `ceph_release_string`, `ceph_strings_empty`, global `string_tree` and `string_tree_lock`.

Dependencies: Ceph string comparison/ref helpers and RCU free path. Used indirectly by object locator namespace handling (`pool_ns`) across Ceph code, including request target setup.

Integration role: reduces duplicate namespace/string allocations and provides shared refcounted string lifetime.

Risks: global mutable singleton means contention is possible; insertion/retry path handles races with concurrently dying nodes via `kref_get_unless_zero`; correctness depends on removing dead nodes before reusing equal strings.

Study notes: the interesting part is the two-phase lookup/insert with retry around zero-ref race windows.

## `sources/bpf-next/net/ceph/striper.c`
Purpose: file-layout striping math. Converts file byte ranges to object extents and back for striped Ceph layouts.

Important symbols/configuration: `ceph_calc_file_object_mapping`, `ceph_file_to_extents`, `ceph_iterate_extents`, `ceph_extent_to_file`, `ceph_get_num_objects`, plus internal extent lookup/merge helpers. Behavior depends on `stripe_unit`, `stripe_count`, and `object_size`.

Dependencies: Ceph layout/types and callers like `osd_client.c::calc_layout`.

Integration role: translates higher-level file offsets into object-number/object-offset ranges that OSD requests operate on.

Risks: callers must provide sorted file extents when accumulating into a shared `object_extents` list; list ordering/merge invariants are checked late with `WARN`; reverse mapping allocates variable numbers of file extents and assumes valid layout geometry.

Study notes: start with `ceph_calc_file_object_mapping`; the rest mostly builds batching/merging and reverse-mapping on top of that primitive.

## `sources/bpf-next/net/compat.c`
Purpose: 32-bit compatibility layer for networking syscalls and ancillary data on compat tasks.

Important symbols/configuration: `__get_compat_msghdr`, `get_compat_msghdr`, `cmsghdr_from_user_compat_to_kern`, `put_cmsg_compat`, `scm_detach_fds_compat`, and `COMPAT_SYSCALL_DEFINE*` wrappers including `socketcall`. `CONFIG_COMPAT_32BIT_TIME` gates a legacy `recvmmsg_time32` entry point.

Dependencies: generic socket/syscall internals, SCM fd passing, compat pointer conversion, audit, and user-copy helpers. Not Ceph-specific despite being in the manifest.

Integration role: ABI adaptation layer that repacks 32-bit userspace socket/message layouts into native kernel forms and back, especially control-message alignment differences.

Risks: user-memory parsing is length/alignment sensitive; ancillary-data conversion mixes compat/native header sizes and time structure translation; `socketcall` multiplexing preserves old ABI surface and broadens bug impact.

Study notes: focus on the control-message conversion path first; it is the most error-prone and the reason this file exists.
