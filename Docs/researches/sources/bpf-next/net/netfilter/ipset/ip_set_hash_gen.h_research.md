# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_gen.h

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_gen.h`
- Purpose: large generic template implementing hash-based `ipset` variants, including storage, lookup, resize, GC, dump, and create-time setup.
- Important symbols:
  - Core storage: `struct hbucket`, `struct htable`, `struct htype`, region-lock helpers (`ahash_numof_locks`, `ahash_region`).
  - Hashing: `HKEY(...)` uses `jhash2` over fixed-sized element structs.
  - Runtime operations: `mtype_add()`, `mtype_del()`, `mtype_test()`, `mtype_resize()`, `mtype_flush()`, `mtype_destroy()`, `mtype_list()`, `mtype_head()`.
  - Concurrency helpers: `mtype_uref()` for dump pinning, `mtype_gc()`/`mtype_gc_do()` for deferred expiration, `mtype_cancel_gc()`.
  - Optional feature macros drive specialization: `IP_SET_HASH_WITH_NETS`, `..._NETMASK`, `..._BITMASK`, `..._MARKMASK`, `..._MULTI`, `IP_SET_EMIT_CREATE`.
- Dependencies/integration:
  - Requires per-type macros/functions for element equality, serialization, masking, parser entry points, and sometimes CIDR behavior.
  - Integrates with `ip_set_core` extensions and per-set locks; userspace writes are serialized by nfnetlink while readers use RCU.
- Risks/constraints:
  - Resize logic is complex and concurrency-heavy: old tables stay alive via `ref`/`uref` until readers/dumps/GC finish.
  - Bucket growth and region `maxelem` enforcement can return `-EAGAIN`, `-ERANGE`, or `-IPSET_ERR_HASH_FULL` depending on path.
  - Timeout GC and resize both mutate bucket topology, increasing bug surface for stale-pointer or ext-size accounting issues.
  - Hash keying assumes `HKEY_DATALEN` is a multiple of `u32`.
- Study notes: this header is the main implementation engine for all hash set types. Concrete `.c` files mostly define element shape and packet/netlink parsing; the hard behavior is here.
