## `sources/bpf-next/drivers/cxl/core/edac.c`
- Implements CXL-to-EDAC bridging for device/region RAS features: patrol scrub, DDR5 ECS, memory sparing, and soft PPR. The top-level entry points are `devm_cxl_memdev_edac_register()` and `devm_cxl_region_edac_register()`, which build `struct edac_dev_feature[]` and register them with `edac_dev_register()`.
- Important symbols are the per-feature contexts (`cxl_patrol_scrub_context`, `cxl_ecs_context`, `cxl_mem_sparing_context`, `cxl_ppr_context`), the feature UUID lookups via `cxl_feature_info(to_cxlfs(...), ...)`, and the EDAC op tables (`cxl_ps_scrub_ops`, `cxl_ecs_ops`, `cxl_*_sparing_ops`, `cxl_sppr_ops`). Maintenance-style repair actions funnel through `cxl_perform_maintenance()`.
- Integration depends on mailbox feature helpers from `features.c` (`cxl_get_feature()`, `cxl_set_feature()`), mailbox transport from `mbox.c` (`cxl_internal_send_cmd()` indirectly), topology/DPA locks from `hdm.c` (`cxl_rwsem.region`, `cxl_rwsem.dpa`), and cached event records (`cxl_store_rec_*()` consumers) to validate in-use repair requests against current-boot error evidence.
- Risks/study notes: region scrub reads aggregate `min_cycle` across targets but otherwise return the last target’s `cap/cycle/flags`, so mixed-device regions are only partially normalized; ECS helpers do not visibly bounds-check `fru_id` against `num_media_frus`; repair record caches are capped (`200`) and aged out (`10` days), keyed only by DPA, so older or duplicate-location evidence is intentionally discarded; mutable operations require `CAP_SYS_RAWIO`.

## `sources/bpf-next/drivers/cxl/core/features.c`
- Provides CXL feature discovery, bulk get/set transport, and FWCTL exposure. `devm_cxl_setup_features()` materializes `struct cxl_features_state`, while `devm_cxl_setup_fwctl()` exposes non-kernel-exclusive features to userspace through `fwctl`.
- Core symbols are the kernel-exclusive UUID list `cxl_exclusive_feats[]`, the feature cache accessor `to_cxlfs()`, the mailbox wrappers `cxl_get_feature()` / `cxl_set_feature()`, and `cxl_feature_info()` for UUID-to-entry lookup. `get_supported_features()` batches `GET_SUPPORTED_FEATURES` reads to respect mailbox payload size.
- FWCTL integration is policy-heavy: `cxlctl_validate_set_features()` checks `feat->flags`, `feat->effects`, and the caller scope before allowing `SET_FEATURE`; `cxlctl_get_supported_features()` scrubs exclusive features by clearing changeability on the returned entries; `cxlctl_set_feature()` rejects exclusive UUIDs outright with `-EPERM`.
- Risks/study notes: `cxl_set_feature()` always forces `CXL_SET_FEAT_FLAG_DATA_SAVED_ACROSS_RESET`, effectively overriding caller intent for that flag; feature-effect validation rejects background commands and any reserved effect bits, so user writeability is intentionally narrower than raw hardware capability; returned supported-feature counts include kernel-exclusive entries even though some are made read-only to userspace.

## `sources/bpf-next/drivers/cxl/core/hdm.c`
- Owns HDM decoder discovery/programming and DPA resource accounting. It defines the global lock set `struct cxl_rwsem cxl_rwsem` and is the source of decoder enumeration for switch and endpoint ports.
- Key flows are `devm_cxl_setup_hdm()`, `devm_cxl_enumerate_decoders()`, `init_hdm_decoder()`, and the DPA helpers `cxl_dpa_setup()`, `devm_cxl_dpa_reserve()`, `cxl_dpa_alloc()`, `cxl_dpa_free()`. Passthrough and DVSEC-emulated decoders are special cases for missing HDM capability or legacy endpoint configurations.
- Integration spans hardware register parsing (`parse_hdm_decoder_caps()`), decoder object creation (`cxl_switch_decoder_alloc()`, `cxl_endpoint_decoder_alloc()`), endpoint DVSEC metadata from PCI-side code, and DPA/resource tracking used later by poison, tracing, and repair paths.
- Risks/study notes: allocation/commit/free ordering is strict (`port->hdm_end`, `port->commit_end`, decoder id ordering), so out-of-order teardown or programming is treated as busy/error rather than repaired automatically; the skip-accounting logic is subtle and partition-aware by design; committed endpoint decoders reserve DPA as part of enumeration, so discovery errors can leave partially described topology until devm unwind.

## `sources/bpf-next/drivers/cxl/core/mbox.c`
- Central mailbox layer for CXL memdev commands, user ioctl dispatch, command enumeration from CEL, event log draining, poison list retrieval, sanitize helpers, and common state initialization (`cxl_mailbox_init()`, `cxl_memdev_state_create()`).
- Important symbols are the UAPI-visible command table `cxl_mem_commands[]`, the raw-command deny lists (`cxl_disabled_raw_commands[]`, `security_command_sets[]`), `cxl_internal_send_cmd()` for transport/error normalization, and CEL walkers (`cxl_enumerate_cmds()`, `cxl_walk_cel()`) that populate `enabled_cmds`, poison support, security support, and feature capability level.
- Integration role is broad: user ioctls in `memdev.c` call `cxl_query_cmd()` / `cxl_send_cmd()`; event handling emits tracepoints and stores repair evidence through `cxl_event_trace_record()`; partition, timestamp, dirty-shutdown, poison, and sanitize helpers are reused across the core.
- Risks/study notes: payload screening is intentionally selective and opcode-specific, not a full semantic verifier; raw commands are allowed only when configured, not locked down, and not in protected/security classes; event-record draining clears hardware records after tracing, so trace consumers are the long-term visibility path; `cxl_mem_get_poison()` relies on device progress through the `MORE` flag and enforces a software cap via `mds->poison.max_errors`.

## `sources/bpf-next/drivers/cxl/core/mce.c`
- Registers a machine-check notifier that handles aliasing for CXL cache-backed mappings. When an MCE hits a usable physical address, it tries to offline the corresponding SPA cache alias page as well.
- The main logic is `cxl_handle_mce()`: validate MCE usability, locate the owning memdev endpoint, translate SPA to alias SPA with `cxl_port_get_spa_cache_alias()`, and invoke `memory_failure()` plus `set_mce_nospec()` on the alias PFN.
- Integration is through `devm_cxl_register_mce_notifier()`, which installs the notifier in `cxl_memdev_state_create()` and unregisters it with a devm action.
- Risks/study notes: the handler does nothing unless the alias resolves to a valid PFN, so missing alias metadata degrades silently to standard MCE handling; its scope is limited to alias-page offlining, not full CXL event decoding.

## `sources/bpf-next/drivers/cxl/core/mce.h`
- Tiny configuration gate for the MCE helper. It exposes `devm_cxl_register_mce_notifier()` when `CONFIG_CXL_MCE` is enabled and otherwise provides an inline `-EOPNOTSUPP` stub.
- The file’s role is to keep `memdev.c` unconditionally callable while making MCE support compile-time optional.
- Dependency surface is minimal: only `struct device` and `struct notifier_block` consumers.
- Study note: callers must treat `-EOPNOTSUPP` as a supported “feature absent” outcome, which `cxl_memdev_state_create()` already does.

## `sources/bpf-next/drivers/cxl/core/memdev.c`
- Implements the `cxl_memdev` device model: character device lifetime, sysfs attributes, ioctl dispatch, poison/debug helpers, firmware upload plumbing, sanitize notifier setup, and optional attachment to higher-level drivers.
- Important symbols include the teardown/serialization lock `cxl_memdev_rwsem`, the device type `cxl_memdev_type`, ioctl path (`cxl_memdev_ioctl()`, `__cxl_memdev_ioctl()`), sysfs groups for base/ram/pmem/security attributes, firmware upload ops (`cxl_memdev_fw_ops`), and helpers that mark mailbox commands exclusive to the kernel (`set_exclusive_cxl_commands()`, `clear_exclusive_cxl_commands()`).
- Integration role: bridges mailbox/state from `mbox.c` into a user-visible `/dev/cxl/...` node and sysfs tree, surfaces security controls via `cxl_mem_sanitize()`, exposes poison injection/clear/list trigger helpers used by debug or tracing flows, and creates memdev instances via `__devm_cxl_add_memdev()`.
- Risks/study notes: many sysfs files are capability-driven and disappear unless poison/security/fw support was discovered; shutdown detaches `cxlmd->cxlds` under `cxl_memdev_rwsem`, so consumers must always re-check the pointer under lock; firmware upload assumes offline activation only and chunks mailbox transfers on payload-size/alignment rules.

## `sources/bpf-next/drivers/cxl/core/pci.c`
- Supplies PCI/CXL transport helpers: downstream port creation support, DVSEC range decoding, media-ready polling, endpoint HDM enable policy, CDAT retrieval over DOE, bandwidth/latency estimation, GPF timeout setup, and reset-detection helpers for endpoint decoders.
- Key routines are `cxl_await_media_ready()`, `cxl_dvsec_rr_decode()`, `cxl_hdm_decode_init()`, `read_cdat_data()`, `cxl_pci_setup_regs()`, and `cxl_gpf_port_setup()`. `devm_cxl_add_dport_by_dev()` is the port-topology entry point.
- Integration is with `hdm.c` for decoder emulation/enable sequencing, PCI DOE for CDAT table fetch, register-location discovery for component mappings, and root-decoder policy checks that gate whether legacy DVSEC ranges are acceptable.
- Risks/study notes: HDM enable policy is conservative by design and may leave a device in DVSEC-emulation mode if live ranges are already active and platform-approved; CDAT parsing must reconstruct entries across DOE responses and restore an overwritten dword, so table ingestion is easy to misread; GPF setup maximizes timeout knobs rather than tuning per-platform.

## `sources/bpf-next/drivers/cxl/core/pmem.c`
- Provides the core bridge objects that connect CXL topology to LIBNVDIMM concepts: a root-relative `cxl_nvdimm_bridge` and per-memdev `cxl_nvdimm` devices.
- Important symbols are the device types `cxl_nvdimm_bridge_type` and `cxl_nvdimm_type`, the discovery helper `cxl_find_nvdimm_bridge()`, and the creation paths `__devm_cxl_add_nvdimm_bridge()` / `devm_cxl_add_nvdimm()`.
- Integration role: a root CXL port can host an NVDIMM bridge if PMEM support is enabled, and each `cxl_memdev` can then be bound under that bridge as a `pmem%d` child once the bridge driver has registered an `nvdimm_bus`.
- Risks/study notes: attach success is validated by checking that a driver bound to the new device, so failure can reflect either absence of PMEM support or a race with teardown; `devm_cxl_add_nvdimm()` intentionally takes both the root `uport_dev` lock and the bridge device lock before trusting `nvdimm_bus`.

## `sources/bpf-next/drivers/cxl/core/pmu.c`
- Minimal CXL PMU device registration helper. It wraps PMU register blocks in a `cxl_pmu` device and publishes it on the CXL bus.
- The only exported entry point is `devm_cxl_pmu_add()`, which fills `struct cxl_pmu` with association metadata, points `base` at `regs->pmu`, names the device `pmu_mem%d.%d`, and uses a devm unregister action.
- Integration role is narrow: callers provide the already-mapped PMU register block and association id/index; this file only handles generic device lifetime.
- Risks/study notes: the visible switch in `devm_cxl_pmu_add()` only handles `CXL_PMU_MEMDEV`, so any future `enum cxl_pmu_type` expansion needs matching naming/validation here to avoid undefined setup paths.
