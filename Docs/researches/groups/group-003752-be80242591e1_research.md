## `sources/bpf-next/include/linux/damon.h`
- Purpose: primary public kernel header for DAMON (Data Access MONitor) core types and APIs. It defines the monitoring model (`damon_ctx` -> targets -> regions), DAMOS action schemes, quota/watermark/filter logic, and the low-level ops contract used by address-space-specific backends.
- Important symbols/config: `DAMON_MIN_REGION_SZ`, `DAMOS_MAX_SCORE`; core structs `damon_region`, `damon_target`, `damon_ctx`, `damon_attrs`; scheme structs `damos`, `damos_quota`, `damos_watermarks`, `damos_filter`; ops vtable `damon_operations`; config gate `#ifdef CONFIG_DAMON` switches real APIs vs declarations absent entirely.
- Dependencies/integration: depends on kernel list/mutex/completion/task infrastructure, memcg IDs, random sampling, and VM concepts like `PAGE_SIZE`. Integrates with backend implementations via `enum damon_ops_id` and callback table, and with policy/application code via scheme lists, filters, quota goals, and safe cross-thread callbacks (`damon_call`, `damos_walk`).
- Risks/study notes: this is state-heavy and concurrency-sensitive; comments explicitly require non-kdamond threads to mutate `damon_ctx` only through safe APIs. Several fields are marked “private” but still exposed in the struct layout, so out-of-tree code can misuse invariants. Scheme behavior is highly config/backend dependent: some actions and filter types are only supported by specific ops backends.

## `sources/bpf-next/include/linux/dasd_mod.h`
- Purpose: tiny DASD module-facing declaration header.
- Important symbols/config: forward declaration for `struct gendisk`; single exported function `dasd_biodasdinfo(struct gendisk *disk, dasd_information2_t *info)`.
- Dependencies/integration: pulls ABI/type definitions from `asm/dasd.h`; intended for block/DASD code that needs BIOS-style DASD info for a disk object.
- Risks/study notes: almost all semantics live elsewhere; callers must know `dasd_information2_t` layout from architecture-specific headers and handle absence/failure via the function return value.

## `sources/bpf-next/include/linux/davinci_emac.h`
- Purpose: platform-data header for TI DaVinci EMAC/MDIO support.
- Important symbols/config: `struct mdio_platform_data` with `bus_freq`; `struct emac_platform_data` with MAC address, register offsets, RAM layout, PHY selection string contract, RMII/version flags, and interrupt enable/disable hooks; enum `EMAC_VERSION_{1,2}`.
- Dependencies/integration: legacy non-DT platform integration point for DaVinci Ethernet drivers; depends on Ethernet address sizing (`ETH_ALEN`) and optionally NVMEM consumer support.
- Risks/study notes: `phy_id` uses a string protocol with three modes (`NULL`, empty string, `"bus:addr"`), so callers must preserve that exact semantic distinction. Raw offsets/addresses imply tight coupling to SoC memory maps and driver expectations.

## `sources/bpf-next/include/linux/dax.h`
- Purpose: public API for DAX devices and filesystem/block-layer DAX helpers.
- Important symbols/config: `struct dax_operations`, `struct dax_holder_operations`, `enum dax_access_mode`; lifecycle helpers (`alloc_dax`, `put_dax`, `kill_dax`), FS-DAX attachment (`fs_dax_get_by_bdev`, `fs_dax_get`, `fs_put_dax`), layout-breaking APIs, iomap helpers (`dax_iomap_rw`, `dax_iomap_fault`), and low-level copy/flush/direct-access helpers.
- Dependencies/integration: integrates filesystem, block, MM, iomap, poison recovery, and pmem-style direct mapping. Extensive `CONFIG_DAX`, `CONFIG_FS_DAX`, `CONFIG_BLOCK`, and `CONFIG_DEV_DAX_HMEM_DEVICES` gates provide either full APIs or inline stubs.
- Risks/study notes: behavior changes materially under config gates; many helpers silently degrade to `NULL`, `0`, or `-EOPNOTSUPP`, so callers must not assume DAX support exists. There is a visible prototype mismatch in the disabled `dax_layout_busy_page_range()` stub (`pgoff_t start, pgoff_t nr_pages`) versus the enabled declaration (`loff_t start, loff_t end`), worth checking in implementation/call sites. The header also encodes subtle sync semantics: `MAP_SYNC` support depends on both inode DAX state and `dax_synchronous()`.

## `sources/bpf-next/include/linux/dca.h`
- Purpose: API for DCA (Direct Cache Access) providers and requesters.
- Important symbols/config: notifier registration; provider/domain structs; `struct dca_ops` with requester add/remove, CPU tag lookup, and device-managed query; provider allocation/registration helpers; requester API `dca_add_requester`, `dca_remove_requester`, `dca_get_tag`, `dca3_get_tag`.
- Dependencies/integration: PCI-centric (`struct pci_bus`) cache-hinting framework used by capable devices/providers; sysfs support is exposed through internal helper declarations.
- Risks/study notes: API is callback-heavy and topology-sensitive. `dca_priv()` relies on extra private bytes being laid out directly after `struct dca_provider`, so allocation size discipline matters. `DCA_GET_TAG_TWO_ARGS` suggests compatibility handling in callers.

## `sources/bpf-next/include/linux/dcache.h`
- Purpose: core VFS dentry cache data structure and API header.
- Important symbols/config: `struct qstr`, `struct dentry`, `struct dentry_operations`, `enum dentry_flags`; reference helpers (`dget`, `dput`, `dget_parent`), lookup/manipulation APIs (`d_lookup`, `d_add`, `d_move`, `d_rehash`, `d_drop`), and many type/introspection helpers (`d_is_dir`, `d_is_symlink`, `d_real`, `d_inode`).
- Dependencies/integration: foundational to VFS path lookup and mount/overlay/filesystem integration. Uses RCU, seqlocks, hashed lists, lockref, fsnotify flags, and overlay/union hooks (`d_real`, `d_backing_inode`).
- Risks/study notes: heavily concurrency-sensitive; comments explicitly call out lock ordering and callback locking rules. Negative/positive state is subtle: `d_is_negative()` currently only checks miss type and contains a `TODO` about whiteouts, while `d_really_is_negative()` instead keys off `d_inode == NULL`. Filesystem code must choose the right helper depending on layering and whiteout semantics.

## `sources/bpf-next/include/linux/dccp.h`
- Purpose: small helper header for parsing DCCP headers beyond the UAPI layout.
- Important symbols/config: `dccp_hdrx()`, `__dccp_basic_hdr_len()`, `dccp_hdr_seq()`, `__dccp_hdr_len()`.
- Dependencies/integration: sits on top of `uapi/linux/dccp.h` and uses network byte-order helpers and packet-type-dependent header sizing.
- Risks/study notes: assumes the buffer contains enough bytes for optional extended headers. Sequence number assembly depends on `dccph_x`; mixed 48-bit/24-bit handling is encoded directly here, so protocol parsers must use these helpers rather than reimplement.

## `sources/bpf-next/include/linux/debug_locks.h`
- Purpose: global lock-debugging control and reporting interface.
- Important symbols/config: `debug_locks`, `debug_locks_silent`, `__debug_locks_off()`, `debug_locks_off()`, `DEBUG_LOCKS_WARN_ON()`, `SMP_DEBUG_LOCKS_WARN_ON()`, optional lockdep-backed reporting helpers.
- Dependencies/integration: hooks into oops state, WARN infrastructure, instrumentation boundaries, and lockdep when enabled.
- Risks/study notes: `DEBUG_LOCKS_WARN_ON()` has side effects beyond logging: it permanently disables lock debugging via `debug_locks_off()`. Callers should treat it as a one-way circuit breaker, not a cheap assertion.

## `sources/bpf-next/include/linux/debugfs.h`
- Purpose: full public API for debugfs object creation and simple attribute/file helpers.
- Important symbols/config: typed creators (`debugfs_create_u{8,16,32,64}`, bool, string, blob, regset32, arrays), file creation APIs including `_Generic`-selected `debugfs_create_file`, attribute helper macros `DEFINE_DEBUGFS_ATTRIBUTE*`, cancellation support, and `debugfs_initialized()`.
- Dependencies/integration: relies on VFS, seq_file, file_operations, and optional runtime PM in regset dumping. All real functionality is gated by `CONFIG_DEBUG_FS`; disabled builds return `ERR_PTR(-ENODEV)` or no-op stubs rather than `NULL`.
- Risks/study notes: API intentionally encourages callers to ignore creation failures, but that only works if later removal helpers are used consistently with error dentries. The `_Generic` `debugfs_create_file` overload is convenient but type-sensitive: wrong fops pointer type changes which wrapper gets called. Cancellation hooks indicate debugfs file ops may run concurrently with teardown and need explicit coordination.

## `sources/bpf-next/include/linux/debugobjects.h`
- Purpose: API for runtime tracking of object lifecycle correctness.
- Important symbols/config: `enum debug_obj_state`, `struct debug_obj`, `struct debug_obj_descr`, lifecycle calls `debug_object_init/activate/deactivate/destroy/free/assert_init`, and active-state tracking.
- Dependencies/integration: generic facility used by subsystems to register object-type-specific state machines through `debug_obj_descr`.
- Risks/study notes: all semantics are descriptor-driven; correctness depends on providing meaningful fixup callbacks and state meanings. When `CONFIG_DEBUG_OBJECTS` is off, everything compiles away, so code cannot rely on these calls for functional behavior.

## `sources/bpf-next/include/linux/decompress/bunzip2.h`
- Purpose: declaration for the bzip2 decompressor entry point used by kernel decompression code.
- Important symbols/config: `int bunzip2(...)` with inbuf/fill/flush/output/position/error callback signature.
- Dependencies/integration: matches the generic decompressor callback shape used across preboot/initramfs decompression.
- Risks/study notes: interface is stream-capable via `fill`/`flush` callbacks; callers must honor ownership and buffer-size conventions from the generic decompression framework rather than assuming a pure in-memory transform.

## `sources/bpf-next/include/linux/decompress/generic.h`
- Purpose: common abstraction for decompressor entry points plus compression-method autodetection.
- Important symbols/config: `typedef decompress_fn`, detailed contract comment for `inbuf`, `fill`, `flush`, `outbuf`, `posp`, and `decompress_method()`.
- Dependencies/integration: shared by gzip/xz/lz4/lzma/lzo/zstd/bzip2 wrappers and preboot/initramfs loaders.
- Risks/study notes: the long comment is the real API spec. Callers must distinguish “all input preloaded” (`len != 0`, `fill == NULL`) from streaming mode (`len == 0`). Buffer sizing expectations are decompressor-specific and intentionally delegated to `XXX_IOBUF_SIZE` conventions.

## `sources/bpf-next/include/linux/decompress/inflate.h`
- Purpose: declaration for gzip/inflate decompressor wrapper.
- Important symbols/config: `int gunzip(...)`.
- Dependencies/integration: same generic decompression callback contract as other algorithms; commonly paired with `decompress_method()`.
- Risks/study notes: name is `gunzip` rather than `inflate`, so generic dispatch code typically maps algorithm detection to this wrapper.

## `sources/bpf-next/include/linux/decompress/mm.h`
- Purpose: memory-allocation shim layer for decompressor code, with separate preboot (`STATIC`) and normal kernel modes.
- Important symbols/config: preboot globals `malloc_ptr`, `malloc_count`, trivial `malloc/free`, aliases `large_malloc/large_free`, and `INIT`/`STATIC` macros; non-STATIC mode maps to `kmalloc/kfree/vmalloc/vfree`.
- Dependencies/integration: preboot mode depends on external `free_mem_ptr` / `free_mem_end_ptr` symbols and relocation constraints; standalone mode depends on slab/vmalloc/init headers.
- Risks/study notes: preboot allocator is intentionally simplistic: no per-allocation metadata, LIFO-free not enforced, and all memory resets only when `malloc_count` returns to zero. Architectures can null out `STATIC_RW_DATA`, so code must tolerate these globals being defined in unusual linkage contexts.

## `sources/bpf-next/include/linux/decompress/unlz4.h`
- Purpose: declaration for LZ4 decompressor wrapper.
- Important symbols/config: `int unlz4(...)`.
- Dependencies/integration: conforms to the generic callback-based decompressor contract.
- Risks/study notes: no local buffer constants or semantics here; all operational details are external.

## `sources/bpf-next/include/linux/decompress/unlzma.h`
- Purpose: declaration for LZMA decompressor wrapper.
- Important symbols/config: `int unlzma(...)`.
- Dependencies/integration: generic decompression interface participant.
- Risks/study notes: parameter naming uses `posp`, consistent with generic API; otherwise just a thin declaration.

## `sources/bpf-next/include/linux/decompress/unlzo.h`
- Purpose: declaration for LZO decompressor wrapper.
- Important symbols/config: `int unlzo(...)`.
- Dependencies/integration: generic decompression interface participant.
- Risks/study notes: same streaming/memory caveats as the other decompressors apply.

## `sources/bpf-next/include/linux/decompress/unxz.h`
- Purpose: declaration for XZ decompressor wrapper, explicitly usable for kernel, initramfs, and initrd.
- Important symbols/config: `int unxz(...)`.
- Dependencies/integration: same common decompressor contract, but the file uses `0BSD` SPDX unlike most neighboring GPL headers.
- Risks/study notes: mixed licensing may matter if code is reused separately; otherwise this is just the wrapper signature.

## `sources/bpf-next/include/linux/decompress/unzstd.h`
- Purpose: declaration for Zstandard decompressor wrapper.
- Important symbols/config: `int unzstd(...)`.
- Dependencies/integration: generic decompression interface participant.
- Risks/study notes: function name is the only exposed API; all zstd-specific workspace assumptions live elsewhere.

## `sources/bpf-next/include/linux/delay.h`
- Purpose: kernel delay/sleep API spanning busy-wait and scheduler-based sleeps.
- Important symbols/config: global calibration state `loops_per_jiffy`/`lpj_fine`; busy-wait helpers `udelay`, `mdelay`, `ndelay`; sleep helpers `msleep`, `usleep_range_state`, `usleep_range`, `usleep_range_idle`, `ssleep`, `fsleep`; `MAX_UDELAY_MS` and `USLEEP_RANGE_UPPER_BOUND`.
- Dependencies/integration: depends on architecture-specific `asm/delay.h`, scheduler task states, jiffies, and time-unit macros.
- Risks/study notes: the header itself warns against overusing `mdelay()`. `fsleep()` encodes policy: <=10us uses busy wait, mid-range uses `usleep_range`, long durations use `msleep`; behavior degrades when high-res timers are unavailable. `ndelay()` is only microsecond-granular underneath because it delegates to `udelay(DIV_ROUND_UP(x, 1000))`.

## `sources/bpf-next/include/linux/delayacct.h`
- Purpose: per-task delay accounting structures and inline hooks.
- Important symbols/config: `struct task_delay_info` holds timing/counter fields for blkio, swapin, reclaim, thrashing, compaction, wp-copy, and IRQ delays; static key `delayacct_key`; init/free and event boundary helpers like `delayacct_blkio_start/end`.
- Dependencies/integration: tied to `task_struct->delays`, taskstats UAPI, slab cache allocation, jump labels, and current task context.
- Risks/study notes: almost all runtime overhead is gated twice: compile-time `CONFIG_TASK_DELAY_ACCT` and runtime `static_branch_unlikely(&delayacct_key)`. Callers must pair start/end hooks correctly and only expect stats when the task has an allocated `delays` object.

## `sources/bpf-next/include/linux/delayed_call.h`
- Purpose: tiny deferred-callback container used as a “poor man’s closure”.
- Important symbols/config: `struct delayed_call`, `DEFINE_DELAYED_CALL`, `set_delayed_call`, `do_delayed_call`, `clear_delayed_call`.
- Dependencies/integration: generic utility used anywhere teardown or post-processing needs a stored function+argument pair.
- Risks/study notes: no ownership or idempotence semantics are enforced. `clear_delayed_call()` only nulls the function pointer, not the arg, so stale args remain in memory but are ignored.

## `sources/bpf-next/include/linux/dev_printk.h`
- Purpose: device-scoped printk helper API and macro layer.
- Important symbols/config: core emitters (`dev_printk_emit`, `_dev_err`, etc.), message indexing wrappers, `dev_<level>` macros, `dev_dbg` dynamic-debug selection, `*_once`, `*_ratelimited`, `dev_WARN*`, and probe-error helpers `dev_err_probe` / `dev_warn_probe`.
- Dependencies/integration: integrates printk, dynamic debug, ratelimiting, device naming/driver strings, and compile-time `dev_fmt()` customization.
- Risks/study notes: macro expansion path matters. `dev_printk()` bypasses `dev_fmt()`, while `dev_err()`-style macros apply it. Debug output semantics vary across `CONFIG_PRINTK`, `CONFIG_DYNAMIC_DEBUG`, `DEBUG`, and `VERBOSE_DEBUG`. Rate-limited debug uses both descriptor enablement and ratelimit state.

## `sources/bpf-next/include/linux/devcoredump.h`
- Purpose: device coredump framework API for exposing crash data via sysfs/uevents.
- Important symbols/config: timeout constant `DEVCD_TIMEOUT`; scatterlist cleanup helper `_devcd_free_sgtable`; dump creation APIs `dev_coredumpv`, `dev_coredumpm_timeout`, `dev_coredumpsg`, `dev_coredumpm`; lifecycle helper `dev_coredump_put`.
- Dependencies/integration: tied to device model, modules, vmalloc/slab, scatterlists, and userspace retrieval through the devcoredump framework.
- Risks/study notes: disabled-config stubs free or discard the supplied data immediately, so callers must not assume persistence after calling. `_devcd_free_sgtable()` assumes any chained SG tables are freed exactly once from the first table head.

## `sources/bpf-next/include/linux/devfreq-event.h`
- Purpose: framework header for event counters feeding devfreq policies.
- Important symbols/config: `struct devfreq_event_dev`, `struct devfreq_event_data`, `struct devfreq_event_ops`, `struct devfreq_event_desc`; management APIs for enable/disable/reset/set/get and phandle-based lookup/registration.
- Dependencies/integration: bridges device-specific counters into the devfreq ecosystem, often via DT phandles and PM event/count semantics.
- Risks/study notes: only `set_event` and `get_event` are mandatory ops. When `CONFIG_PM_DEVFREQ_EVENT` is off, most APIs return `-EINVAL` or error pointers, so caller code must tolerate feature absence. `enable_count` implies nested enable/disable balancing in the implementation.

## `sources/bpf-next/include/linux/devfreq-governor.h`
- Purpose: internal governor-side header for devfreq policies.
- Important symbols/config: governor event constants (`DEVFREQ_GOV_START`, etc.), feature flags (`IMMUTABLE`, `IRQ_DRIVEN`), sysfs attribute flags, `struct devfreq_governor`, and core monitor helpers (`devfreq_monitor_start/stop/...`).
- Dependencies/integration: sits between `devfreq` core and governor implementations; depends on `struct devfreq` and device profiles from `devfreq.h`.
- Risks/study notes: comments state callbacks run with `devfreq->lock` held, so governor code must avoid lock inversions or sleeping assumptions. `devfreq_update_stats()` here is a thin inline that fails if the profile lacks `get_dev_status`.

## `sources/bpf-next/include/linux/devfreq.h`
- Purpose: main public API and data model for generic non-CPU DVFS.
- Important symbols/config: governor names; transition notifier constants; `struct devfreq_dev_profile`, `struct devfreq`, `struct devfreq_stats`, `struct devfreq_simple_ondemand_data`, `struct devfreq_passive_data`; add/remove/suspend/resume/update APIs; OPP/notifier integration.
- Dependencies/integration: deeply tied to the driver core (`struct device`), OPP, PM QoS, delayed work, thermal cooling, notifiers, and optional DT-based devfreq discovery.
- Risks/study notes: `struct devfreq` is mutex-protected; governors accessing it outside their callback context must lock it explicitly. Passive governor data has core-owned fields (`this`, `nb`, `cpu_data_list`) that callers must not initialize manually. Disabled-config stubs often return success-ish values (`0`) for unregister/suspend paths but error pointers for creation, so feature probing must be careful.

## `sources/bpf-next/include/linux/devfreq_cooling.h`
- Purpose: glue between devfreq-managed devices and the thermal cooling framework.
- Important symbols/config: `struct devfreq_cooling_power` with optional `get_real_power`; registration helpers `of_devfreq_cooling_register_power`, `of_devfreq_cooling_register`, `devfreq_cooling_register`, `devfreq_cooling_em_register`, `devfreq_cooling_unregister`.
- Dependencies/integration: depends on `devfreq`, `thermal`, and optionally energy-model style power estimation.
- Risks/study notes: if `get_real_power` is absent, the framework falls back to precomputed tables scaled by utilization from `devfreq->last_status`, so stats quality directly affects thermal decisions. All registration helpers degrade to `ERR_PTR(-EINVAL)` when `CONFIG_DEVFREQ_THERMAL` is off.

## `sources/bpf-next/include/linux/device-mapper.h`
- Purpose: principal public/internal API for device-mapper targets, tables, and mapped devices.
- Important symbols/config: queue modes, `struct target_type`, `struct dm_target`, `struct dm_dev`, constructor/destructor/map/endio callback typedefs, target feature bits, table creation/completion/swap APIs, mapped-device lifecycle, zone-reporting hooks, early boot creation, parsing helpers, and DM logging macros.
- Dependencies/integration: integrates block layer (`bio`, `request`, queues, zoned devices, crypto, dax), module registration, ioctl path forwarding, and target-specific table parsing. This is the contract every DM target implementation must satisfy.
- Risks/study notes: callback semantics are nontrivial: map/endio return codes have multiple meanings, and request-based versus bio-based paths diverge. Many booleans in `struct dm_target` are core/target coordination flags with strict semantics (`flush_bypasses_map`, `accounts_remapped_io`, `needs_bio_set_dev`). Since the struct exposes these flags directly, out-of-tree targets can break subtle invariants easily.

## `sources/bpf-next/include/linux/device.h`
- Purpose: central driver-core header defining `struct device` and generic device-model APIs.
- Important symbols/config: `struct device`, `struct device_type`, attribute helper macros (`DEVICE_ATTR_*`), device links/types/location/removability enums, driver override helpers, registration/add/remove APIs, locking helpers/guards, firmware-node helpers, device creation helpers, and supplier/consumer link APIs.
- Dependencies/integration: this is the hub for the Linux driver model; it pulls in bus/class/devres/driver subheaders, PM, DMA, firmware nodes, IOMMU, MSI, sysfs, and energy model support.
- Risks/study notes: `struct device` is extremely broad and config-sensitive; many members exist only under specific configs, but layout is still public to in-kernel users. The driver override API is lock-protected and should be used instead of touching fields directly. Device lifecycle is reference-counted and release-callback-driven; misuse commonly causes leaks or use-after-free.

## `sources/bpf-next/include/linux/device/bus.h`
- Purpose: bus-level driver-core API and `struct bus_type` definition.
- Important symbols/config: `struct bus_type` callbacks (`match`, `probe`, `sync_state`, PM, DMA configure/cleanup, offline/online, etc.), bus registration/rescan APIs, bus attributes, generic device match helpers, bus/device iteration, and bus notifier events.
- Dependencies/integration: used by every bus implementation and by driver-core enumeration/matching logic. Closely tied to `struct device`, `struct device_driver`, kobjects, and PM.
- Risks/study notes: `match()` may be called with or without the device lock held, which affects callback design. Bus notifiers are called with the target device pointer and often with device locking already in place, so notifier work must avoid reentrant driver-core operations.

## `sources/bpf-next/include/linux/device/class.h`
- Purpose: class-layer driver-core API and `struct class` definition.
- Important symbols/config: `struct class`, class/device iteration helpers, class compatibility layer, class and class-attribute registration helpers, and `class_interface`.
- Dependencies/integration: offers higher-level grouping above buses for user-visible device categories and sysfs layout.
- Risks/study notes: class callbacks like `devnode`, `namespace`, and ownership hooks affect userspace-visible paths and permissions. `class_compat` exists for legacy link compatibility, suggesting migration/compat burden in consumers.

## `sources/bpf-next/include/linux/device/devres.h`
- Purpose: managed resource API for device-bound allocations and cleanup.
- Important symbols/config: raw devres primitives (`devres_alloc/add/find/remove/release`), group APIs, managed allocation helpers (`devm_kmalloc`, `devm_kcalloc`, `devm_krealloc_array`, `devm_kstrdup`, per-cpu alloc, ioremap helpers), and action registration (`devm_add_action`, `devm_add_action_or_reset`).
- Dependencies/integration: tightly tied to `struct device` lifetime; used pervasively by drivers to simplify probe/remove cleanup.
- Risks/study notes: helper APIs frequently return `NULL` on overflow or allocation failure, and array helpers explicitly protect via `check_mul_overflow`. Actions are matched by both function and data pointer, so removal/reset logic depends on exact identity, not semantic equality.

## `sources/bpf-next/include/linux/device/driver.h`
- Purpose: driver-core definition of `struct device_driver` and related registration/iteration APIs.
- Important symbols/config: `enum probe_type`, `struct device_driver`, driver registration/find/wait APIs, driver attributes, override helper, device iteration/find helpers, deferred probe APIs, and `module_driver` / `builtin_driver` convenience macros.
- Dependencies/integration: this is the driver half of the device/bus/driver-core triad, wired into buses, PM, module ownership, OF/ACPI matching, and sysfs.
- Risks/study notes: `probe_type` materially changes probing behavior and boot-time parallelism. The comment on `p_cb.post_unbind_rust` shows ongoing Rust-specific extension inside otherwise generic C driver-core structures. `sync_state` semantics mirror those in `struct device`/`struct bus_type` and are easy to mis-handle.

## `sources/bpf-next/include/linux/device/faux.h`
- Purpose: simple helper API for creating driver-core-visible devices without a “real” bus/resource model.
- Important symbols/config: `struct faux_device`, `struct faux_device_ops`, creation/destruction APIs, and drvdata wrappers.
- Dependencies/integration: builds directly on `struct device`; intended for firmware-loading or similar attachment points where `platform_device` would be overkill.
- Risks/study notes: header comment makes the design intent explicit: no real resources, minimal bus/driver binding logic. Since this is a convenience abstraction, users still inherit normal device lifetime and callback correctness requirements from the core.

## `sources/bpf-next/include/linux/device_cgroup.h`
- Purpose: inline permission helpers for device cgroup / BPF device access enforcement.
- Important symbols/config: access bits `DEVCG_ACC_*`, device-type bits `DEVCG_DEV_*`, core check `devcgroup_check_permission()`, and inode-oriented wrappers `devcgroup_inode_permission()` and `devcgroup_inode_mknod()`.
- Dependencies/integration: plugs VFS inode permission/mknod paths into cgroup device policy enforcement; enabled for either `CONFIG_CGROUP_DEVICE` or `CONFIG_CGROUP_BPF`.
- Risks/study notes: helpers intentionally bypass checks for non-device inodes and for `WHITEOUT_DEV` char-device whiteouts. Disabled-config stubs return success unconditionally, so callers must treat these as authorization hooks only, not general validation.
