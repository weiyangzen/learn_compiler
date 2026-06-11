## `sources/bpf-next/drivers/nvdimm/nd_perf.c`
- Purpose: generic perf PMU support for NVDIMM devices; exposes fixed event IDs via sysfs and registers/unregisters a `struct nvdimm_pmu` with perf.
- Important symbols/config: `EVENT(...)` codes, `NVDIMM_EVENT_ATTR(...)`, `nvdimm_pmu_events_group`, `nvdimm_pmu_format_group`, `register_nvdimm_pmu()`, `unregister_nvdimm_pmu()`. The `event` format is `config:0-4`.
- Dependencies/integration: depends on libnvdimm-provided `struct nvdimm_pmu`, perf PMU APIs, sysfs attribute groups, CPU hotplug APIs, NUMA/cpumask helpers. Registration wires platform device state into the PMU and adds a dynamic `cpumask` sysfs group.
- Risks/study notes: hotplug migration logic chooses a replacement CPU from arch mask or NUMA node; if no valid CPU exists `nd_pmu->cpu` can end up invalid until an online callback repairs it. Cleanup is manual for dynamically allocated attr groups, so lifetime/order in error paths is important.

## `sources/bpf-next/drivers/nvdimm/nd_virtio.c`
- Purpose: virtio-pmem flush path implementation; translates `nd_region` flush requests into virtqueue requests and supports async flush via chained BIOs.
- Important symbols/config: `virtio_pmem_host_ack()`, `virtio_pmem_flush()`, `async_pmem_flush()`, `struct virtio_pmem_request`. Flush requests use `VIRTIO_PMEM_REQ_TYPE_FLUSH`.
- Dependencies/integration: tied to `virtio_pmem.h` state (`req_vq`, `req_list`, locks, waitqueues) and libnvdimm `nd_region->provider_data` carrying the `virtio_device`. `async_pmem_flush()` is used as region flush callback by `virtio_pmem.c`.
- Risks/study notes: queue-full handling uses a wait/list scheme under `pmem_lock`; correctness depends on host acks waking both the completed request and one deferred waiter. `virtqueue_kick()` failure and device reset state both collapse to `-EIO`.

## `sources/bpf-next/drivers/nvdimm/of_pmem.c`
- Purpose: device-tree frontend for registering `pmem-region` resources as libnvdimm buses and regions.
- Important symbols/config: `of_pmem_region_probe()`, `of_pmem_region_remove()`, compatible strings `"pmem-region"` and `"pmem-region-v2"`, optional DT boolean `"volatile"`.
- Dependencies/integration: allocates `struct of_pmem_private`, registers an `nvdimm_bus`, then creates either volatile or persistent regions from `pdev->resource[]`; sets `ND_REGION_PAGEMAP`, and for persistent regions also `ND_REGION_PERSIST_MEMCTRL`.
- Risks/study notes: partial region creation failures are only warned, not rolled back; bus stays registered even if some resources fail. Study the split between volatile vs persistent region creation and how DT resource layout drives region topology.

## `sources/bpf-next/drivers/nvdimm/pfn.h`
- Purpose: on-media superblock definition for PFN/DAX namespaces.
- Important symbols/config: `PFN_SIG`, `DAX_SIG`, `struct nd_pfn_sb`; versioned fields include `dataoff`, `npfns`, `mode`, legacy `start_pad`, `end_trunc`, `align`, `page_size`, `page_struct_size`, `checksum`.
- Dependencies/integration: consumed by PFN/DAX setup and validation in `pfn_devs.c`; field layout is ABI-relevant because it is persisted on the namespace at fixed offset.
- Risks/study notes: comments explicitly mark `start_pad` as deprecated and explain legacy dax breakage; version-minor gates in readers are essential for backward compatibility.

## `sources/bpf-next/drivers/nvdimm/pfn_devs.c`
- Purpose: manages `nd_pfn` devices, sysfs attributes, PFN superblock validation/initialization, and `dev_pagemap` setup for fsdax/ram-like namespaces.
- Important symbols/config: sysfs attrs `mode`, `align`, `uuid`, `namespace`, `resource`, `size`, `supported_alignments`; constructors `nd_pfn_create()`, `nd_pfn_probe()`, validator `nd_pfn_validate()`, initializer `nd_pfn_init()`, exported `nvdimm_setup_pfn()`.
- Dependencies/integration: depends on `pfn.h`, namespace I/O helpers, badblocks handling, `devm_namespace_enable/disable()`, `memremap_compat_align()`, and region seeds from the libnvdimm core. It is the bridge from namespace metadata to live fsdax page mapping geometry.
- Risks/study notes: validation is strict on signature, checksum, parent UUID, alignment, page size, and resource boundaries; mismatches often return `-EOPNOTSUPP` rather than silently adapting. Metadata clearing for PFN_MODE_PMEM temporarily re-enables the namespace and writes zero pages over badblock-covered memmap space.

## `sources/bpf-next/drivers/nvdimm/pmem.c`
- Purpose: main persistent-memory block/DAX driver; handles BIO I/O, poison clearing, dax direct access, disk attachment, and region event handling.
- Important symbols/config: `pmem_submit_bio()`, `__pmem_direct_access()`, `pmem_recovery_write()`, `pmem_attach_disk()`, `nd_pmem_probe()`, `nd_pmem_notify()`, `write_cache` sysfs attr. DAX ops are `direct_access`, `zero_page_range`, `recovery_write`.
- Dependencies/integration: integrates libnvdimm namespaces/regions, PFN metadata from `pfn_devs.c`, badblocks, `dev_pagemap`, block layer, and dax core. Probe tries BTT/PFN/DAX personalities before falling back to raw pmem disk attachment.
- Risks/study notes: poison handling is central: reads fail on bad ranges, writes may attempt `nvdimm_clear_poison()`, and DAX recovery writes serialize page-aligned recovery. `pmem_attach_disk()` has several mutually exclusive mapping modes (`devm_memremap_pages` vs `devm_memremap`), so study how `data_offset` and `pfn_pad` alter visible capacity.

## `sources/bpf-next/drivers/nvdimm/pmem.h`
- Purpose: shared PMEM driver definitions, mainly `struct pmem_device`.
- Important symbols/config: `struct pmem_device` fields track physical base, PFN data offset, mapped virtual address, immutable size, trimmed pad, badblocks state, dax device, gendisk, and `dev_pagemap`; declaration of `__pmem_direct_access()`.
- Dependencies/integration: consumed by `pmem.c` and test tooling (`tools/testing/nvdimm` per comment). Also provides `test_and_clear_pmem_poison()` abstraction gated by `CONFIG_MEMORY_FAILURE`.
- Risks/study notes: `data_offset` being non-zero means the namespace hosts a PFN instance; that distinction shapes block capacity and DAX mapping logic elsewhere.

## `sources/bpf-next/drivers/nvdimm/ramdax.c`
- Purpose: synthetic NVDIMM/libnvdimm backend for RAM-backed persistent-memory resources, including label emulation and region creation.
- Important symbols/config: `LABEL_AREA_SIZE`, `struct ramdax_dimm`, `ramdax_register_dimm()`, `ramdax_register_region()`, `ramdax_ctl()` with `ND_CMD_GET_CONFIG_SIZE/GET_CONFIG_DATA/SET_CONFIG_DATA`.
- Dependencies/integration: registers an `nvdimm_bus`, creates `nvdimm` objects with labeling support, exposes label area via memremapped tail of each resource, and creates pmem regions over the remaining capacity.
- Risks/study notes: resource capacity is reduced by `LABEL_AREA_SIZE`; config-data bounds checks use `size_add()`/`struct_size()`. Error handling in `ramdax_probe_of()` notes a FIXME: already-registered DIMMs are not unwound on later failure.

## `sources/bpf-next/drivers/nvdimm/region.c`
- Purpose: device-driver layer for `nd_region` devices; activates regions, initializes badblocks, registers namespaces, and manages region-level notifications/removal.
- Important symbols/config: `nd_region_probe()`, `nd_region_remove()`, `nd_region_notify()`, `nd_region_init()/exit()`. It also creates BTT/PFN/DAX seed devices after namespace discovery.
- Dependencies/integration: depends on activation logic in `region_devs.c`, badblocks population, namespace registration, and child device notification/unregistration APIs.
- Risks/study notes: namespace registration failures are intentionally non-fatal if some peers succeeded; userspace is expected to re-enable the region to retry failed discoveries. Removal assumes device-lock context when dropping badblocks sysfs state.

## `sources/bpf-next/drivers/nvdimm/region_devs.c`
- Purpose: core region object implementation: creation/destruction, sysfs attributes, flush-hint mapping, lane allocation, alignment policy, and region capability helpers.
- Important symbols/config: `nd_region_activate()`, `nvdimm_pmem_region_create()`, `nvdimm_volatile_region_create()`, `nvdimm_flush()`, `generic_nvdimm_flush()`, `nvdimm_has_flush()`, `nvdimm_has_cache()`, `is_nvdimm_sync()`, many region sysfs attrs (`align`, `deep_flush`, `available_size`, `mappingN`, etc.).
- Dependencies/integration: underpins both persistent and volatile regions, consumes DIMM flush-hint resources, exports helpers used by pmem, namespace management, and security state handling. It also carries `provider_data`, `flush` callback, interleave-set cookies, and seed advancement.
- Risks/study notes: flush-hint mapping deduplicates identical pages after per-DIMM mapping. Alignment rules require interleave-width divisibility, and cache invalidation may fail hard if a DIMM is flagged incoherent and the arch lacks `cpu_cache_invalidate_all()` support.

## `sources/bpf-next/drivers/nvdimm/security.c`
- Purpose: NVDIMM passphrase/security orchestration around kernel keyrings and DIMM security ops.
- Important symbols/config: module param `key_revalidate`, helpers for key lookup/payload extraction, exported `nvdimm_security_unlock()`, overwrite polling via `nvdimm_security_overwrite_query()`, and `nvdimm_security_store()` command parser (`freeze`, `disable`, `update`, `erase`, `overwrite`, master variants).
- Dependencies/integration: depends on DIMM-specific `sec.ops`, encrypted keys, bus reconfiguration lock, delayed work for overwrite progress, and sysfs notification nodes.
- Risks/study notes: operations freeze on invalid/missing keys or bad security state; overwrite is asynchronous and pins the device until query completion. The zero-key fallback is used when no base key is supplied, which is intentional behavior to match disabled/default-password flows.

## `sources/bpf-next/drivers/nvdimm/virtio_pmem.c`
- Purpose: virtio front-end that discovers a host-provided pmem range and registers it as a libnvdimm region with async flush support.
- Important symbols/config: `id_table`, `init_vq()`, `virtio_pmem_validate()`, `virtio_pmem_probe()/remove()/freeze()/restore()`, feature `VIRTIO_PMEM_F_SHMEM_REGION`.
- Dependencies/integration: uses `struct virtio_pmem` from the header, registers an `nvdimm_bus`, and creates an `nd_region` with flags `ND_REGION_PAGEMAP` and `ND_REGION_ASYNC`, with flush callback `async_pmem_flush`.
- Risks/study notes: shared-memory-region feature is optional and explicitly disabled if region discovery fails. `virtio_device_ready()` is called before region creation because libnvdimm may start using the region before generic virtio probe completion.

## `sources/bpf-next/drivers/nvdimm/virtio_pmem.h`
- Purpose: private interface for the virtio pmem driver pair.
- Important symbols/config: `struct virtio_pmem_request` (request/response plus waitqueues and deferral list node) and `struct virtio_pmem` (virtqueue, flush mutex, nvdimm bus descriptor, request list, spinlock, range info).
- Dependencies/integration: shared by `virtio_pmem.c` and `nd_virtio.c`; declares `virtio_pmem_host_ack()` and `async_pmem_flush()`.
- Risks/study notes: the split between `flush_lock` and `pmem_lock` is deliberate: one serializes guest flush semantics, the other protects virtqueue/request-list state.

## `sources/bpf-next/drivers/nvme/Kconfig`
- Purpose: top-level menu wrapper for NVMe support.
- Important symbols/config: pulls in `drivers/nvme/common/Kconfig`, `host/Kconfig`, and `target/Kconfig`.
- Dependencies/integration: purely build/config plumbing; no code paths.
- Risks/study notes: this file only structures menu visibility, so feature semantics live in the subordinate Kconfig files.

## `sources/bpf-next/drivers/nvme/Makefile`
- Purpose: top-level NVMe build composition.
- Important symbols/config: always descends into `common/`, `host/`, and `target/`.
- Dependencies/integration: build-system entry point only.
- Risks/study notes: no conditional logic here; per-feature gating is delegated to child Makefiles/Kconfig.

## `sources/bpf-next/drivers/nvme/common/Kconfig`
- Purpose: common NVMe authentication/keyring config options.
- Important symbols/config: `NVME_KEYRING`, `NVME_AUTH`, `NVME_AUTH_KUNIT_TEST`; selects `KEYS`, crypto DH groups, SHA libs, and KUnit dependencies.
- Dependencies/integration: enables shared crypto/keyring code used by Fabrics host paths and tests.
- Risks/study notes: `NVME_AUTH_KUNIT_TEST` depends on both `KUNIT` and `NVME_AUTH`; it is default-enabled under `KUNIT_ALL_TESTS`.

## `sources/bpf-next/drivers/nvme/common/Makefile`
- Purpose: build rules for common NVMe support objects.
- Important symbols/config: `nvme-auth.o` from `auth.o`, `nvme-keyring.o` from `keyring.o`, and `tests/auth_kunit.o` under `CONFIG_NVME_AUTH_KUNIT_TEST`.
- Dependencies/integration: `ccflags-y += -I$(src)` allows local header inclusion across the common subtree.
- Risks/study notes: module/object split mirrors Kconfig: authentication and keyring can be enabled independently.

## `sources/bpf-next/drivers/nvme/common/auth.c`
- Purpose: shared NVMe authentication primitives: DH group/hash lookup, key parsing, HMAC helpers, DH session-key derivation, and TLS PSK derivation helpers.
- Important symbols/config: `nvme_auth_get_seqnum()`, `nvme_auth_extract_key()`, `nvme_auth_hmac_*()`, `nvme_auth_transform_key()`, `nvme_auth_gen_session_key()`, `nvme_auth_generate_psk()`, `nvme_auth_generate_digest()`, `nvme_auth_derive_tls_psk()`.
- Dependencies/integration: uses crypto KPP/DH, SHA/HMAC helpers, base64, CRC32, and exports routines consumed by NVMe host authentication code and tests. The persisted/encoded key format expects `DHHC-1:<hash>:...`.
- Risks/study notes: sensitive buffers are usually wiped with `kfree_sensitive()`/`memzero_explicit()`. SHA-512 is supported for some DH-HMAC-CHAP operations but explicitly rejected for TLS PSK derivation/digest generation.

## `sources/bpf-next/drivers/nvme/common/keyring.c`
- Purpose: defines the NVMe TLS PSK key type and the global `.nvme` keyring, plus lookup/refresh/default-selection helpers.
- Important symbols/config: `nvme_keyring_id()`, `nvme_tls_key_lookup()`, `nvme_tls_psk_refresh()`, `nvme_tls_psk_default()`, private key type `psk`.
- Dependencies/integration: used by host TLS/authentication flows; key descriptions encode PSK version, generated/retained flag, hash/cipher ID, host NQN, subsystem NQN, and optionally digest.
- Risks/study notes: default-PSK selection is policy encoded in `nvme_tls_psk_prio[]` and prefers retained over generated, version 1 over version 0, and SHA-384 over SHA-256. Match logic is description-prefix based, so identity string format stability matters.

## `sources/bpf-next/drivers/nvme/common/tests/auth_kunit.c`
- Purpose: KUnit coverage for TLS PSK derivation helpers in the common auth layer.
- Important symbols/config: `test_nvme_auth_derive_tls_psk()`, cases for SHA-256, SHA-384, and SHA-512, helper `kunit_add_kfree_action()`.
- Dependencies/integration: exercises `nvme_auth_generate_psk()`, `nvme_auth_generate_digest()`, and `nvme_auth_derive_tls_psk()` with fixed vectors.
- Risks/study notes: the SHA-512 case intentionally asserts that digest generation is unsupported (`-EINVAL`), so the test documents a current capability boundary rather than full algorithm parity.

## `sources/bpf-next/drivers/nvme/host/Kconfig`
- Purpose: host-side NVMe feature matrix.
- Important symbols/config: core options `NVME_CORE`, `BLK_DEV_NVME`, `NVME_MULTIPATH`, `NVME_VERBOSE_ERRORS`, `NVME_HWMON`, fabrics transports (`NVME_RDMA`, `NVME_FC`, `NVME_TCP`, `NVME_TCP_TLS`), host auth (`NVME_HOST_AUTH`), and Apple platform driver (`NVME_APPLE`).
- Dependencies/integration: controls compilation of host transport/core code and pulls in common auth/keyring pieces where needed, e.g. `NVME_HOST_AUTH` selects `NVME_AUTH` and `NVME_KEYRING`.
- Risks/study notes: TLS support is layered under `NVME_TCP`; Fabrics and host auth are decoupled options, so authentication code exists even beyond pure TCP TLS.

## `sources/bpf-next/drivers/nvme/host/Makefile`
- Purpose: build rules for host-side NVMe components.
- Important symbols/config: composes `nvme-core.o`, `nvme.o`, `nvme-fabrics.o`, transport modules, `nvme-apple.o`; `nvme-core-y` conditionally adds verbose errors, tracing, multipath, ZNS, hwmon, and host auth.
- Dependencies/integration: maps Kconfig options directly to compilation units.
- Risks/study notes: `auth.o` is linked into `nvme-core` only when `CONFIG_NVME_HOST_AUTH` is enabled, so host auth is a core extension, not a separate module.

## `sources/bpf-next/drivers/nvme/host/apple.c`
- Purpose: Apple ANS2 platform NVMe host driver with RTKit/SART/NVMMU integration, custom queue submission/completion, reset, power-domain, and suspend/resume handling.
- Important symbols/config: hardware descriptors `apple_nvme_t8015_hw`/`apple_nvme_t8103_hw`; queue structures, `apple_nvmmu_tcb`, PRP setup helpers, submission paths `apple_nvme_submit_cmd_t8015()`/`_t8103()`, reset path `apple_nvme_reset_work()`, and probe/remove/shutdown PM hooks.
- Dependencies/integration: deeply tied to generic NVMe host core (`nvme_ctrl`, blk-mq, request completion), Apple RTKit and SART subsystems, platform MMIO resources, and device-tree compatibles. It uses one admin and one I/O queue, with special tag-space/NVMMU constraints.
- Risks/study notes: controller behavior differs sharply by SoC generation (`has_lsq_nvmmu`); command tags are shared across queues on newer hardware, so reserved tags and queue depths are tightly managed. Error recovery is reset-centric since command abort is unsupported, and the driver explicitly warns RTKit crash is effectively unrecoverable without reboot.

## `sources/bpf-next/drivers/nvme/host/auth.c`
- Purpose: host-side DH-HMAC-CHAP protocol engine for NVMe-oF controllers, including secure concatenation to TLS PSKs.
- Important symbols/config: `struct nvme_dhchap_queue_context`, workqueues/pools, message builders/parsers (`nvme_auth_set_dhchap_*`, `nvme_auth_process_dhchap_*`), queue worker `nvme_queue_auth_work()`, control entry points `nvme_auth_negotiate()`, `nvme_auth_wait()`, `nvme_auth_init_ctrl()`, `nvme_auth_free()`.
- Dependencies/integration: builds on `drivers/nvme/common/auth.c`, NVMe Fabrics command submission, controller options (`dhchap_secret`, `dhchap_ctrl_secret`, `concat`, `tls_key`, queue counts), and keyring refresh helpers. Admin queue auth can additionally derive and install a generated TLS PSK.
- Risks/study notes: queue contexts cache DH state and sensitive buffers and must be reset/freed carefully. Authentication failures are often translated to protocol-specific status plus transport error, and secure concatenation is admin-queue-only and depends on successful session-key negotiation.

## `sources/bpf-next/drivers/nvme/host/constants.c`
- Purpose: verbose string tables for opcodes and status codes.
- Important symbols/config: arrays `nvme_ops`, `nvme_admin_ops`, `nvme_fabrics_ops`, `nvme_statuses`; helpers `nvme_get_error_status_str()`, `nvme_get_opcode_str()`, `nvme_get_admin_opcode_str()`, `nvme_get_fabrics_opcode_str()`.
- Dependencies/integration: compiled into `nvme-core` only with verbose error support; used for human-readable logging/debug output.
- Risks/study notes: coverage is sparse-array based and falls back to `"Unknown"` for unlisted values; status lookup masks with `NVME_SCT_SC_MASK`, so only status-code bits are interpreted here.
