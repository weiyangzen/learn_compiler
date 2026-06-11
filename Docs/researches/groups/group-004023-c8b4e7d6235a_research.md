## `sources/bpf-next/mm/vmstat.c`
- Purpose: core VM accounting backend for zone/node/global counters, per-CPU event accumulation, NUMA stats, fragmentation metrics, and `/proc`/`debugfs` reporting. Major symbols are `vm_zone_stat[]`, `vm_node_stat[]`, `vm_numa_event[]`, per-CPU `vm_event_states`, and the stat-threshold logic (`calculate_*_threshold()`, `refresh_zone_stat_thresholds()`).
- Integration: heavily config-gated (`CONFIG_SMP`, `CONFIG_NUMA`, `CONFIG_PROC_FS`, `CONFIG_COMPACTION`, `CONFIG_VM_EVENT_COUNTERS`); exports the page-state mutators used by the rest of MM (`mod_*_page_state`, `inc_*`, `dec_*`), installs CPU-hotplug hooks, creates `buddyinfo`/`pagetypeinfo`/`vmstat`/`zoneinfo`, and runs periodic flushing on `mm_percpu_wq`.
- Risks/study notes: correctness depends on subtle preemption/IRQ rules around per-CPU diffs; counters are intentionally approximate until folded; some proc/debug output reads locklessly with `data_race()` for diagnostics only; negative totals are possible transiently and explicitly tolerated for a few stats; NUMA stat toggling clears counters and flips a static branch.

## `sources/bpf-next/mm/workingset.c`
- Purpose: tracks refault distance and workingset transitions using shadow entries stored in xarrays after eviction; key pieces are `pack_shadow()/unpack_shadow()`, `workingset_eviction()`, `workingset_test_recent()`, `workingset_refault()`, and the `shadow_nodes` shrinker.
- Integration: ties memcg+lruvec state to page-cache/swap reclaim; updates VM stats such as `WORKINGSET_REFAULT_*`, `WORKINGSET_ACTIVATE_*`, `WORKINGSET_RESTORE_*`; when `CONFIG_LRU_GEN` is enabled, the logic switches to generation/tier-aware tokens (`lru_gen_eviction/refault`).
- Risks/study notes: refault distance arithmetic intentionally tolerates counter wrap and can misclassify very old shadows; memcg IDs may be recycled, causing speculative false activations; shadow-node reclaim relies on xarray and inode lock ordering and only expects nodes containing value entries.

## `sources/bpf-next/mm/zpdesc.h`
- Purpose: defines `struct zpdesc`, a zsmalloc descriptor that overlays selected `struct page` fields, plus conversion/locking helpers like `zpdesc_page()`, `zpdesc_folio()`, `page_zpdesc()`, `zpdesc_lock()`, and `__zpdesc_set_zsmalloc()`.
- Integration: this is the ABI bridge that lets zsmalloc treat backing folios/pages as pool descriptors while still calling generic MM/folio APIs; static layout checks (`ZPDESC_MATCH`, `static_assert(sizeof...)`) enforce binary compatibility with `struct page`.
- Risks/study notes: extremely layout-fragile by design; comments explicitly warn not to expand into `memcg_data` overlap; `first_obj_offset` only has 24 usable bits, with upper bits reserved for `PGTY_zsmalloc`.

## `sources/bpf-next/mm/zsmalloc.c`
- Purpose: compressed-object allocator built from size classes and chained “zspages”; main concepts are object handles (`location_to_obj`, `handle_to_obj`), `struct size_class`, `struct zspage`, free-object linking via `struct link_free`, and public APIs like `zs_malloc()`, `zs_free()`, `zs_obj_read_*()`, `zs_obj_write()`, `zs_compact()`, `zs_create_pool()`.
- Integration: depends on `zpdesc.h` for page overlay helpers, updates zone stat `NR_ZSPAGES`, exposes a shrinker for internal compaction, optionally supports migration/compaction through `movable_operations`, and creates debugfs class stats under `CONFIG_ZSMALLOC_STAT`.
- Risks/study notes: lock hierarchy is strict (`page_lock -> pool->lock -> class->lock -> zspage->lock`); objects may span pages, so read/write/copy paths have careful kmap ordering; size-class merging means many requested sizes share one class; deferred free and migration paths are complex and highly concurrency-sensitive.

## `sources/bpf-next/mm/zswap.c`
- Purpose: compressed swap cache that stores swapped pages in zsmalloc pools using per-CPU async-compression contexts; central pieces are `struct zswap_pool`, `struct zswap_entry`, `zswap_store()`, `zswap_load()`, `zswap_writeback_entry()`, pool limit checks, and the global LRU/shrinker.
- Integration: uses zsmalloc for storage, xarrays keyed by swap offset for lookup, `crypto_acomp` for compression, memcg/objcg charging for accounting, and a workqueue-driven shrink path to resume swap writeback when the pool is full.
- Risks/study notes: publication order between xarray insertion and LRU addition matters for reclaim safety; pool replacement via module params is refcount/RCU-heavy; large folio swapin is explicitly unsupported; store failure must invalidate stale tree entries to avoid old compressed data overwriting newer swap contents.

## `sources/bpf-next/net/6lowpan/6lowpan_i.h`
- Purpose: private internal header for the 6LoWPAN core; provides `lowpan_is_ll()` and declares `lowpan_ndisc_ops`, `addrconf_ifid_802154_6lowpan()`, plus debugfs init/exit hooks.
- Integration: all users assume the device is already `ARPHRD_6LOWPAN`; debugfs helpers compile to no-ops when `CONFIG_6LOWPAN_DEBUGFS` is off.
- Risks/study notes: small but central glue header; the inline `lowpan_is_ll()` is the common lltype discriminator used by core/debugfs/IPHC code.

## `sources/bpf-next/net/6lowpan/Kconfig`
- Purpose: configuration surface for the subsystem. `6LOWPAN` enables the core, `6LOWPAN_DEBUGFS` gates runtime context inspection, `6LOWPAN_NHC` enables next-header/generic-header compression support, and individual RFC6282/RFC7400 codecs are split into separate tristates.
- Integration: depends on `IPV6`; debugfs additionally depends on `DEBUG_FS`; most compression feature symbols default to `y` once `6LOWPAN_NHC` is enabled.
- Risks/study notes: build/runtime feature matrix is modular rather than monolithic, so header compression support present at runtime depends on which NHC/GHC modules were built and loaded.

## `sources/bpf-next/net/6lowpan/Makefile`
- Purpose: build wiring for the subsystem. The main `6lowpan` object is composed from `core.o iphc.o nhc.o ndisc.o`, with optional `debugfs.o`.
- Integration: each RFC6282/RFC7400 codec is emitted as its own module/object under the matching `CONFIG_6LOWPAN_*` symbol, which matches the `request_module_nowait("nhc_*")` usage in `core.c`.
- Risks/study notes: compression support can be absent even if the core is present; runtime behavior depends on both Kconfig selection and module autoload success.

## `sources/bpf-next/net/6lowpan/core.c`
- Purpose: device registration and module lifecycle for 6LoWPAN. `lowpan_register_netdevice()` sets `ARPHRD_6LOWPAN`, lltype-specific `addr_len`, MTU, context table IDs, and `ndisc_ops`; unregister helpers wrap netdevice teardown.
- Integration: the notifier reacts to `NETDEV_UP/CHANGE/DOWN`; for IEEE 802.15.4 it synthesizes link-local IPv6 addresses from short addresses via `addrconf_ifid_802154_6lowpan()`, and on `DOWN` it clears all IPHC context active bits. Module init also initializes debugfs and requests NHC modules.
- Risks/study notes: short-address SLAAC is tightly constrained by PAN/short-address validity checks; notifier path depends on `__in6_dev_get()` already existing; autoload names are hardcoded, so missing codec modules reduce compression capability rather than failing the core.

## `sources/bpf-next/net/6lowpan/debugfs.c`
- Purpose: debugfs interface for per-device IPHC context tables and IEEE 802.15.4 state. Exposes context flags (`active`, `compression`), prefix/prefix length, a tabular `show` view, and `short_addr` for 802.15.4 devices.
- Integration: operates on `lowpan_dev(dev)->ctx`, using `spin_lock_bh()` around context table reads/writes; `lowpan_dev_debugfs_init()` creates one directory per netdevice and one subdirectory per context ID.
- Risks/study notes: prefix writes parse text with fixed-format `sscanf()` into eight 16-bit chunks; debugfs permissions gate mutability but there is no additional policy layer here; root-level init/exit are global and device init/exit are per-netdevice.

## `sources/bpf-next/net/6lowpan/iphc.c`
- Purpose: IPv6 header compression/decompression for 6LoWPAN IPHC, including stateless/stateful unicast compression, multicast compression, traffic-class/flow-label encoding, and delegated next-header compression via NHC helpers.
- Integration: depends on device lltype, link-layer source/destination addresses, and per-device IPHC context tables. Main entry points are `lowpan_header_decompress()` and `lowpan_header_compress()`, which manipulate `skb` data in place and call `lowpan_nhc_*()` for next-header handling.
- Risks/study notes: parsing is branch-heavy and sensitive to malformed/truncated skb data; context lookup is copied under lock for compression and held under lock for decompression; visible bug/risk: `lowpan_is_linklocal_zero_padded(a)` ignores its parameter and references `hdr` directly, making it macro-context-dependent and easy to misuse.
