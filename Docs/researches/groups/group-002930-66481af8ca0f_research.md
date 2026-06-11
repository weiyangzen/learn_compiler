## `sources/bpf-next/drivers/nvdimm/btt.c`
- Implements the on-media Block Translation Table (BTT) block device: arena discovery/creation, metadata I/O, map/log management, recovery, and the `submit_bio` read/write path that gives sector-level atomicity on top of an NVDIMM namespace.
- Important symbols are arena metadata helpers (`btt_info_read/write`, `alloc_arena`, `discover_arenas`, `create_arenas`), map/log primitives (`btt_map_read/write`, `btt_log_read`, `btt_flog_write`, `log_set_indices`), runtime structures (`freelist`, `rtt`, `map_locks`), and block-device glue (`btt_submit_bio`, `btt_blk_init`, `nvdimm_namespace_attach_btt`). It depends heavily on `nvdimm_read_bytes` / `nvdimm_write_bytes`, namespace enablement, badblock tracking, `nd_region` lanes, debugfs, and optional block integrity.
- Integration role is central: it consumes `struct nd_btt` configuration from device-management code, publishes a `gendisk`, and coordinates with namespace, badblock, and label/version logic. Main risks/study points are crash-consistency ordering (log before map), old-vs-new log padding scheme detection, busy-wait RTT/read race handling, error-flag clearing paths that may force read-only semantics, and many alignment assumptions guarded only by warnings.

## `sources/bpf-next/drivers/nvdimm/btt.h`
- Defines the BTT on-media format and in-memory control structures shared by the implementation: map entry bit layout, log group layout, arena superblock, freelist entries, and top-level `arena_info` / `btt`.
- Important ABI-relevant symbols are `MAP_TRIM_SHIFT`, `MAP_ERR_SHIFT`, `MAP_ENT_NORMAL`, `LOG_SEQ_INIT`, `ARENA_{MIN,MAX}_SIZE`, `struct log_entry`, `struct log_group`, and `struct btt_sb`; these control persistent metadata interpretation and must stay layout-stable. The header also defines flag helpers like `ent_lba()`, `ent_e_flag()`, and `nd_inc_seq()`.
- Integration is broad because both device-management and I/O code use these types. Study notes: `struct btt_sb` is explicitly 4 KiB-like metadata with checksum tail semantics, the “normal” map state is encoded by both flag bits set, and comments document the old `(0,2)` vs new `(0,1)` valid-log-slot schemes that `btt.c` must autodetect.

## `sources/bpf-next/drivers/nvdimm/btt_devs.c`
- Manages the `nd_btt` device object and its sysfs surface, plus BTT metadata validation/version probing before the runtime BTT block layer is attached.
- Key symbols are `__nd_btt_create`, `nd_btt_create`, `nd_btt_probe`, `nd_btt_arena_is_valid`, and `nd_btt_version`; sysfs attributes expose `sector_size`, `uuid`, `namespace`, `size`, and `log_zero_flags`. Dependencies include namespace-claim helpers, `nd_sb_checksum`, raw namespace reads, and region ID allocation.
- Integration role is the control-plane half of BTT: it creates/configures `struct nd_btt`, determines BTT v1.1 vs v2.0 by claim class and initial offset, and registers the device. Risks/study points are the version-dependent `initial_offset` semantics, checksum/signature/parent UUID validation as the gate for arena trust, and the narrow supported LBA-size list which constrains userspace configuration.

## `sources/bpf-next/drivers/nvdimm/bus.c`
- Implements the libnvdimm bus type, device registration lifecycle, ioctl command dispatch for bus and DIMM control nodes, poison-clear accounting, and async probe/unregister orchestration.
- Important symbols include `nvdimm_bus_type`, `nvdimm_bus_register/unregister`, `nd_device_register/unregister`, `__nd_ioctl`, command descriptor tables (`__nd_cmd_{dimm,bus}_descs`), and `nvdimm_clear_poison`. It depends on provider callbacks in `nvdimm_bus_descriptor`, async domains, badrange/badblocks helpers, and user-copy validation.
- Integration role is foundational: every nd device probes through this bus and command ABI. Study notes: ioctl marshalling is table-driven with dynamic field sizing, `ND_CMD_CLEAR_ERROR` is specially gated through namespace occupancy checks, and race control relies on `probe_active`, `ioctl_active`, and the bus reconfiguration mutex rather than per-command serialization alone.

## `sources/bpf-next/drivers/nvdimm/claim.c`
- Provides namespace claim/attach/detach mechanics shared by BTT, PFN, and DAX personalities, plus generic namespace-I/O read/write support and generic superblock checksumming.
- Important symbols are `__nd_attach_ndns`, `__nd_detach_ndns`, `nd_namespace_store`, `nd_sb_checksum`, `nsio_rw_bytes`, and `devm_nsio_enable/disable`. Dependencies include bus locking, badblock queries/clearing, `memcpy_flushcache`, `copy_mc_to_kernel`, and namespace I/O resource mapping.
- Integration role is the bridge between generic namespaces and claiming personalities. Risks/study points are the strict requirement that reconfiguration holds the bus mutex, the poison-clear path only working for aligned non-atomic writes, and the fact that `nd_sb_checksum` assumes all supported superblocks are exactly 4 KiB.

## `sources/bpf-next/drivers/nvdimm/core.c`
- Holds shared core infrastructure: bus-global lists/locks, shared memory-map caching for provider resources, common UUID/size sysfs helpers, bus-level sysfs attributes, firmware activation plumbing, and module init/exit sequencing.
- Key symbols are `nvdimm_bus_lock/unlock`, `devm_nvdimm_memremap`, `nd_fletcher64`, `nd_uuid_store`, `nd_size_select_{show,store}`, and `libnvdimm_init/exit`. Dependencies include the bus type from `bus.c`, mapping reuse via `struct nvdimm_map`, and provider firmware ops.
- Integration role is cross-cutting utility and subsystem bootstrap. Study notes: `devm_nvdimm_memremap` deduplicates mappings by physical offset under the bus lock, `nd_fletcher64` underpins both BTT and label checksum validation, and firmware sysfs visibility is capability-gated at runtime.

## `sources/bpf-next/drivers/nvdimm/dax_devs.c`
- Implements the `nd_dax` personality device wrapper around `nd_pfn` infrastructure for device-dax style namespace claims.
- Important symbols are `nd_dax_alloc`, `nd_dax_create`, `nd_dax_probe`, `to_nd_dax`, and `is_nd_dax`; it reuses `nd_pfn` attribute groups and validation paths. Dependencies are mostly on `pfn` code and namespace claim helpers.
- Integration role is lightweight: allocate/register dax claim devices and validate them against namespace metadata. Study notes: the code deliberately reuses `nd_pfn` embedding and devinit paths, so understanding dax setup requires following PFN helpers not shown here; cleanup symmetry with attach/detach is straightforward but claim-class checks are strict.

## `sources/bpf-next/drivers/nvdimm/dimm.c`
- Defines the active DIMM driver probe/remove path that initializes security state, namespace label area state, cached DPA allocations, and driver-private `nvdimm_drvdata`.
- Important symbols are `nvdimm_probe`, `nvdimm_remove`, and the `nvdimm_driver` registration. Dependencies include security helpers, config-data reads, label parsing (`nvdimm_init_nsarea`, `nd_label_data_init`, `nd_label_reserve_dpa`), and bus locking.
- Integration role is enabling per-DIMM metadata before regions/namespaces can be safely interpreted. Risks/study points are the nuanced `-EACCES` handling that marks DIMMs locked instead of hard-failing in some stages, and the fact that label reservation happens under the bus lock and influences later namespace allocation accounting.

## `sources/bpf-next/drivers/nvdimm/dimm_devs.c`
- Implements DIMM device creation, sysfs attributes, config-data transfer helpers, security/firmware sysfs, DPA resource accounting, and provider-facing convenience APIs.
- Key symbols include `nvdimm_get_config_data`, `nvdimm_set_config_data`, `__nvdimm_create`, `nvdimm_delete`, `nvdimm_allocate_dpa`, `nvdimm_allocated_dpa`, `nd_pmem_available_dpa`, and `nd_pmem_max_contiguous_dpa`. Dependencies span provider `ndctl` commands, security ops, firmware ops, and region alignment data.
- Integration role is large: this file is the DIMM control plane and the backing allocator for namespace label-driven DPA reservations. Study notes: DPA resources are tracked as named `struct resource`s keyed by namespace UUID strings, alignment rules are enforced per interleave-way, and many sysfs knobs are visibility-gated by detected capabilities/security state.

## `sources/bpf-next/drivers/nvdimm/e820.c`
- Small platform driver that instantiates a libnvdimm bus for legacy e820 type-12 persistent-memory ranges and creates pmem regions from iomem resources.
- Important symbols are `e820_pmem_probe`, `e820_register_one`, and `e820_pmem_remove`; configuration is minimal, with provider name set to `"e820"` and region flag `ND_REGION_PAGEMAP` enabled.
- Integration role is an environment-specific frontend into the generic bus/region stack. Study notes: it has no custom control operations, so most behavior comes from generic region/namespace code; failure handling is simple unregister-on-error.

## `sources/bpf-next/drivers/nvdimm/label.c`
- Implements namespace label discovery, validation, checksuming, active-index selection, slot allocation/freeing, label writes, and PMEM namespace label updates across interleave sets.
- Important symbols are `nd_label_data_init`, `nd_label_validate`, `nd_label_write_index`, `nd_label_reserve_dpa`, `nd_pmem_namespace_label_update`, and the GUID/UUID claim-class translation helpers. It depends heavily on `label.h`/`nd.h` field accessors, config-data I/O from DIMMs, and DPA resource management.
- Integration role is the persistent metadata layer for namespace provisioning. Risks/study points are the two-index copy-on-write scheme, version-dependent 128/256-byte label probing, mixed EFI/CXL format support, and update flow that writes new labels, reaps old ones, then flips the namespace index sequence for atomicity.

## `sources/bpf-next/drivers/nvdimm/label.h`
- Defines namespace label/index on-media ABI for EFI-style NVDIMM labels and CXL labels, plus constants and helper declarations used by label management code.
- Important ABI structures are `struct nd_namespace_index`, `struct nvdimm_efi_label`, `struct nvdimm_cxl_label`, and the `NVDIMM_{BTT,BTT2,PFN,DAX}_GUID` constants. Constants like `NSINDEX_ALIGN`, `NSLABEL_FLAG_UPDATING`, and `ND_LABEL_MIN_SIZE` are layout-sensitive.
- Integration role is as the schema contract between DIMM config storage and higher-level provisioning code. Study notes: the comments clearly distinguish region-vs-namespace CXL labels and the index free-bitmap format; any field additions must preserve the conditional-access rules used in `efi_namespace_label_has()`.

## `sources/bpf-next/drivers/nvdimm/namespace_devs.c`
- Implements namespace device creation/probing, sysfs for namespace size/UUID/mode/holder metadata, PMEM DPA allocation growth/shrink logic, label scanning, and registration of namespace devices per region.
- Important symbols are `nd_region_register_namespaces`, `create_namespace_pmem`, `scan_labels`, `__size_store`, `namespace_update_uuid`, `nd_namespace_label_update`, and DPA allocation helpers (`scan_allocate`, `grow_dpa_allocation`, `shrink_dpa_allocation`). Dependencies include DIMM label state, DPA resource trees, claim-class helpers, and region geometry/alignment.
- Integration role is the namespace provisioning control plane between raw region mappings and claim personalities. Risks/study points are the nontrivial DPA allocator rules for contiguous PMEM extents, label-driven reconstruction of namespaces across mappings, and the fact that UUID rename is blocked once labels exist to avoid losing track of previous allocations.

## `sources/bpf-next/drivers/nvdimm/nd-core.h`
- Internal core header for libnvdimm shared objects and APIs: defines `struct nvdimm_bus`, `struct nvdimm`, shared global declarations, and many cross-file helper prototypes.
- Important configuration points are the private `nvdimm_bus` fields (`probe_active`, `ioctl_active`, `mapping_list`, `reconfig_mutex`, `badrange`) and `nvdimm` state (`cmd_mask`, `busy`, security/fw ops). It also provides compile-time stubs when `CONFIG_ND_CLAIM` is disabled.
- Integration role is internal coupling glue. Study notes: many higher-level behaviors depend on these hidden private layouts, especially bus reconfiguration locking and security flag interpretation, so this header is the best map of subsystem-wide control objects.

## `sources/bpf-next/drivers/nvdimm/nd.h`
- Main internal subsystem header: defines core data structures (`nvdimm_drvdata`, `nd_mapping`, `nd_region`, `nd_btt`, `nd_pfn`, `nd_dax`), label field accessors, claim/personality enums, and many inline helpers used across the directory.
- Important symbols include `ND_MAX_LANES`, `INT_LBASIZE_ALIGNMENT`, `NVDIMM_IO_ATOMIC`, the large family of `nsl_get_*` / `nsl_set_*` helpers for EFI/CXL label abstraction, `nd_inc_seq()`, and the `DEFINE_GUARD(nvdimm_bus, ...)` lock wrapper. This header concentrates ABI-adjacent interpretation logic even though it is not itself on-media.
- Integration role is the shared semantic layer for all files here. Study notes: it normalizes EFI vs CXL label formats behind accessors, embeds feature-guarded stubs for BTT/PFN/DAX/claim support, and encodes several subtle invariants such as badblock checks being sector-based and BTT sequence cycling through `01,10,11`.
