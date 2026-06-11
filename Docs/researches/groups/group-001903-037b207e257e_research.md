## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x.h`
- Purpose: primary ETMv4/ETE register/bitfield header plus driver state definitions. It maps the ETM memory/sysreg register space, abstracts access over MMIO vs system registers, and defines the in-memory configuration/save-state structures used by the ETMv4 driver.
- Important symbols: large register offset set (`TRC*`), feature bit masks from `TRCIDR*`/`TRCCONFIGR*`, resource-selector helpers `etm4_res_sel_single()` and `etm4_res_sel_pair()`, sysreg encoding helpers (`ETM4x_REG_NUM_TO_SYSREG`, `READ_ETM4x_REG`, `WRITE_ETM4x_REG`), unified read/write macros (`etm4x_read32/64`, `etm4x_write32/64`), architecture encodings (`ETM_ARCH_VERSION`, `ETM_DEVARCH_*`), and the main state carriers `struct etmv4_config`, `struct etmv4_save_state`, `struct etmv4_drvdata`.
- Dependencies: kernel bitfield/macrology (`BIT`, `GENMASK`, `FIELD_PREP`, `FIELD_FIT`), ARM sysreg accessors from `<asm/sysreg.h>`, IO barrier helpers (`__io_ar`, `__io_bw`), and CoreSight-private constants from `coresight-priv.h`.
- Integration role: this header is the contract shared by ETMv4 implementation files. It standardizes capability discovery, runtime configuration, suspend/resume save state, and per-device bookkeeping across ETMv4 and ETE implementations.
- Risks: extensive macro-generated register lists are easy to drift from architecture specs; `etm4x_sysreg_offset`’s constant/non-constant split means invalid offsets may fail only at runtime; `etm4_res_sel_pair(0)` is explicitly invalid/unpredictable and guarded only by build/runtime assertions.
- Study notes: pay attention to the two access models. `drvdata->base`/`io_mem` decides whether the same logical register is reached by MMIO or sysreg instructions, and several macros enumerate exactly which registers are legal on each path.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-funnel.c`
- Purpose: CoreSight funnel link driver for both static platform funnels and programmable AMBA “dynamic” funnels.
- Important symbols: `struct funnel_drvdata`, register definitions `FUNNEL_FUNCTL`/`FUNNEL_PRICTL`, link callbacks `funnel_enable()`/`funnel_disable()`, hardware helpers `dynamic_funnel_enable_hw()`/`dynamic_funnel_disable_hw()`, and sysfs attributes `priority` plus read-only `funnel_ctrl`.
- Dependencies: CoreSight framework registration (`coresight_register`, `coresight_init_driver`), device claim protocol (`coresight_claim_device_unlocked`), PM runtime, clocks, OF/ACPI discovery, and lock/unlock helpers from `coresight-priv.h`.
- Integration role: acts as a merge link (`CORESIGHT_DEV_SUBTYPE_LINK_MERG`) in a trace path. It tracks per-input-port refcounts via `in->dest_refcnt`, only claims the HW on the first active slave, and programs the port enable mask and priority register.
- Risks: `priority_store()` accepts arbitrary bitmasks with no validation against hardware width; runtime PM is required for sysfs register reads but enable/disable paths rely on higher-level framework sequencing; decrementing `dest_refcnt` assumes balanced enable/disable calls.
- Study notes: the distinction between “static” and “dynamic” is simply whether a resource/MMIO base exists. Static funnels still register as links but skip hardware programming.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-kunit-tests.c`
- Purpose: minimal KUnit coverage for CoreSight topology logic, specifically default sink selection.
- Important symbols: `coresight_test_device()` allocates a fake `coresight_device` and `coresight_platform_data`; `test_default_sink()` builds a synthetic Source -> ETF -> ETR -> CATU graph and asserts `coresight_find_default_sink(src) == etr`.
- Dependencies: KUnit device helpers, CoreSight topology APIs, and internal `coresight_add_out_conn()` from `coresight-platform.c`.
- Integration role: validates graph traversal behavior in isolation from hardware drivers; it shows helpers are not treated as sinks and that a bus source avoids the special processor-source/TRBE path.
- Risks: no NULL-allocation assertions in `coresight_test_device()`; coverage is narrow and only exercises one topology shape.
- Study notes: the comment about avoiding `CORESIGHT_DEV_SUBTYPE_SOURCE_PROC` is significant; default-sink logic has source-subtype-specific behavior elsewhere.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-platform.c`
- Purpose: firmware-topology parser and connection builder for CoreSight devices across DT and ACPI.
- Important symbols: connection constructors `coresight_add_out_conn()` and `coresight_add_in_conn()`, device lookup helpers `coresight_find_device_by_fwnode()` / `coresight_find_csdev_by_fwnode()`, DT parsing path `of_get_coresight_platform_data()`, ACPI graph parsing path `acpi_get_coresight_platform_data()`, and public entrypoints `coresight_get_cpu()`, `coresight_get_static_trace_id()`, `coresight_get_platform_data()`.
- Dependencies: OF graph APIs, ACPI `_DSD` parsing, AMBA/platform/CoreSight buses, fwnode references, and later cleanup via `coresight_release_platform_data()`.
- Integration role: this file turns firmware graph description into `coresight_platform_data` arrays used by every CoreSight driver during probe. It also handles source-side CPU affinity and optional `filter-source` references.
- Risks: output-port uniqueness is enforced only by `src_port`; connection array growth increments `nr_outconns`/`nr_inconns` before realloc succeeds; ACPI parsing is strict and returns `-EPROBE_DEFER` if remote devices are not yet present.
- Study notes: DT legacy bindings are still supported but warned; ACPI support expects a single CoreSight graph and encodes link direction explicitly, unlike DT’s endpoint orientation.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-priv.h`
- Purpose: internal CoreSight-private shared header containing common register offsets, small helper structs, inline lock/unlock primitives, common macros, and private API declarations used across drivers.
- Important symbols: management-register offsets (`CORESIGHT_*`), claim protocol constants, exclusion mode bits (`ETM_MODE_EXCL_*`), simple sysfs register attribute helpers (`coresight_simple_reg32/64`), `struct cs_buffers`, `CS_LOCK()`/`CS_UNLOCK()`, AMBA ID convenience macros (`CS_AMBA_ID*`), and many private framework prototypes.
- Dependencies: generic IO accessors, PM runtime, CoreSight public headers, and AMBA UCI structures.
- Integration role: central glue layer. Most drivers in this subset depend on it for claim/unlock sequences, simple `mgmt` sysfs registers, sink-buffer representation for perf, and shared helper declarations.
- Risks: `CS_LOCK/CS_UNLOCK` are low-level raw register writes with barriers and assume the target implements a standard lock access register; misuse on inaccessible/unclocked hardware would be fragile.
- Study notes: the `coresight_simple_reg*` macros synthesize per-attribute metadata by embedding offsets into attribute wrapper structs; that pattern is reused by replicator/TMC/STM mgmt groups.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-replicator.c`
- Purpose: CoreSight replicator driver for static and programmable dynamic replicators.
- Important symbols: `struct replicator_drvdata`, ID filter registers `REPLICATOR_IDFILTER0/1`, `dynamic_replicator_enable()` / `dynamic_replicator_disable()`, `replicator_enable()` / `replicator_disable()`, reset helpers, and sysfs `mgmt` exposure of the two filter registers.
- Dependencies: CoreSight claim/disclaim helpers, PM runtime/clocks, OF/ACPI matching, AMBA IDs, property lookup for `qcom,replicator-loses-context`, and simple register attribute helpers from `coresight-priv.h`.
- Integration role: registers as a split link (`CORESIGHT_DEV_SUBTYPE_LINK_SPLIT`), manages per-output-path `out->src_refcnt`, and selectively clears an ID filter register to allow trace flow on a chosen output.
- Risks: `inport` is unused in hardware helpers; context-loss recovery is heuristic (`id0==0 && id1==0`); outport validation is only a `WARN_ON`/`-EINVAL`; refcount balance again depends on framework correctness.
- Study notes: static replicators are modeled by `base == NULL`, so the same driver supports topology-only and hardware-programmable variants.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-self-hosted-trace.h`
- Purpose: tiny wrapper for Arm self-hosted trace control register access.
- Important symbols: `read_trfcr()` and `write_trfcr()` operating on `SYS_TRFCR_EL1`, with `isb()` after writes.
- Dependencies: `<asm/sysreg.h>` and the architecture-defined `SYS_TRFCR_EL1` encoding.
- Integration role: gives ETM/ETE code a consistent place to read/write TRFCR without open-coding sysreg access and barriers.
- Risks: no feature probing here; callers must ensure the CPU implements the relevant self-hosted trace feature.
- Study notes: the post-write `isb()` is the only behavioral detail here and is likely required for architecturally visible effect.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-stm.c`
- Purpose: CoreSight STM source driver, bridging generic Linux STM packet APIs to CoreSight hardware and also exposing CoreSight sysfs control.
- Important symbols: large STM register map, `struct stm_drvdata`/`struct channel_space`, source ops `stm_enable()`/`stm_disable()`, generic STM callbacks (`stm_generic_packet`, `stm_generic_link`, `stm_generic_unlink`, `stm_generic_set_options`, `stm_mmio_addr`), probe path `__stm_probe()`, sysfs attributes for hardware events/ports/traceid, and AMBA/platform driver registration.
- Dependencies: generic STM subsystem (`struct stm_data`, `stm_register_device`), CoreSight source ops, trace-id allocator (`coresight_trace_id_get_system_id`), runtime PM/clocks, firmware resource parsing for a second “stimulus” region, and register/simple sysfs helpers.
- Integration role: it is both a CoreSight software trace source and a generic STM provider. The driver enables tracing via CoreSight path control but actual user payload writes come through the generic STM API into mapped channel windows.
- Risks: sysfs enable is limited to `CS_MODE_SYSFS`; packet emission truncates to hardware write granularity and only supports data/flag packets; `boot_nr_channel` module param can override probed port count without visible validation against hardware.
- Study notes: two MMIO regions matter: programming registers and per-channel stimulus space. `stm_generic_packet()` computes packet addresses by combining packet type bits with timestamp/guaranteed/marked flags.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg-configfs.c`
- Purpose: configfs frontend for system-wide CoreSight configuration/features (“syscfg”) management.
- Important symbols: dynamic configfs type allocator `cscfg_create_ci_type()`, configuration view attributes (`description`, `feature_refs`, `enable`, `preset`, preset `values`), feature view attributes (`description`, `matches`, `nr_params`), parameter `value` attribute, and group-registration APIs `cscfg_configfs_add_config/feature()` plus subsystem init/release.
- Dependencies: configfs, `coresight-config.h` descriptor structures, manager device access via `cscfg_device()`, and backend mutators such as `cscfg_config_sysfs_activate()`, `cscfg_config_sysfs_set_preset()`, `cscfg_update_feat_param_val()`, `cscfg_get_named_feat_desc()`.
- Integration role: exposes loaded feature/config descriptors as a writable tree under the `cs-syscfg` subsystem. It is only presentation/control; actual matching/loading/programming lives in `coresight-syscfg.c`.
- Risks: heavy use of devm allocations for configfs objects ties object lifetime to the manager device rather than configfs unregister timing; partial failures while creating nested preset/param groups return errors but do not show explicit local rollback.
- Study notes: because configfs callbacks get only the containing item, parameters are represented as subdirectories with a `value` file rather than dynamically generated per-attribute files.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg-configfs.h`
- Purpose: configfs-side data model for syscfg.
- Important symbols: `CSCFG_FS_SUBSYS_NAME`, wrappers `struct cscfg_fs_config`, `cscfg_fs_feature`, `cscfg_fs_param`, `cscfg_fs_preset`, and init/add/remove prototypes.
- Dependencies: configfs core types plus shared descriptor types from `coresight-syscfg.h`.
- Integration role: provides the per-directory container structs used by `container_of()` in the configfs implementation.
- Risks: these wrappers mostly cache raw descriptor pointers, so correctness depends on descriptor lifetime being longer than configfs object lifetime.
- Study notes: `cscfg_fs_config` is the only wrapper that stores mutable UI state (`active`, `preset`) in addition to the descriptor pointer.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg.c`
- Purpose: central manager for dynamically loading, activating, exposing, and unloading CoreSight feature/config descriptor sets and binding them to registered CoreSight devices.
- Important symbols: global manager `cscfg_mgr` under `cscfg_mutex`; descriptor/device binding helpers (`cscfg_add_csdev_cfg`, `cscfg_load_feat_csdev`, `cscfg_add_feat_to_csdevs`, `cscfg_add_cfg_to_csdevs`); load/unload orchestration (`cscfg_load_config_sets`, `cscfg_unload_config_sets`); device registration (`cscfg_register_csdev`, `cscfg_unregister_csdev`); activation APIs (`cscfg_activate_config`, `cscfg_deactivate_config`, `cscfg_config_sysfs_activate`); device-side programming hooks (`cscfg_csdev_enable_active_config`, `cscfg_csdev_disable_active_config`); and manager lifecycle (`cscfg_init`, `cscfg_exit`).
- Dependencies: `coresight-config.h` descriptor types and programming helpers (`cscfg_reset_feat`, `cscfg_csdev_enable_config`, `cscfg_csdev_disable_config`), ETM perf symlink helpers, configfs frontend, and generic kernel lists/atomics/device model.
- Integration role: this is the policy/control plane. It keeps global descriptor lists, pushes matching features into devices when either side appears, tracks load ownership for safe reverse-order unloading, and coordinates “active configuration” state for sysfs and perf.
- Risks: multiple lifetimes overlap (`devm` csdev allocations, configfs objects, external descriptor owners); unload ordering is strict and enforced by a custom owner stack; config activation relies on `event_ea->var` as the hash key, so descriptor setup elsewhere must be correct.
- Study notes: there are two distinct refcount domains: `sys_active_cnt` blocks edits/unloads globally, while each `config_desc->active_cnt` pins the owning module while that specific configuration is active.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg.h`
- Purpose: public/internal header for the syscfg manager subsystem.
- Important symbols: `enum cscfg_load_ops`, `struct cscfg_manager`, `struct cscfg_registered_csdev`, `enum cscfg_load_owner_type`, `struct cscfg_load_owner_info`, and the exported API prototypes for load/unload, registration, activation, and active-config queries.
- Dependencies: configfs/device/CoreSight core types and descriptor definitions from `coresight-config.h`.
- Integration role: defines the manager/device ownership model consumed by both syscfg core and interested device drivers.
- Risks: `owner_handle` is typeless `void *`; consumers must interpret it consistently with `type`.
- Study notes: `sysfs_active_config`/`sysfs_active_preset` in `struct cscfg_manager` show sysfs mode is intentionally single-selection globally.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-sysfs.c`
- Purpose: generic CoreSight sysfs control layer for enabling sources/sinks, exposing labels, simple register attributes, and creating topology links under sysfs.
- Important symbols: simple read helpers `coresight_simple_show32()` / `coresight_simple_show_pair()`, sysfs path control `coresight_enable_sysfs()` / `coresight_disable_sysfs()`, source validation helper, sink/source `enable_*` attributes, per-type `device_type` table, connection-group helpers (`coresight_create_conns_sysfs_group`, `coresight_add_sysfs_link`, `coresight_make_links`, `coresight_remove_links`), and storage for sysfs-managed paths (`per_cpu(tracer_path)`, `path_idr`).
- Dependencies: global `coresight_mutex`, CoreSight path-building/enabling APIs, PM runtime, firmware-property helpers, IDR, per-CPU storage, and source/sink/link device model types.
- Integration role: this is the user-facing sysfs orchestration layer. It serializes source enable/disable, finds an activated sink, builds a path, assigns a trace ID, and remembers the path either per CPU or by hashed device name depending on source subtype.
- Risks: software/TPDM/other sources use a hash of device name as IDR key, so uniqueness depends on hash choice and `idr_alloc_u32` exact-key behavior; source refcounting and mode transitions assume all sysfs callers are serialized by `coresight_mutex`.
- Study notes: enabled sinks are not auto-selected here; sysfs tracing requires a sink device with `sysfs_sink_activated` already set somewhere along the graph.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-core.c`
- Purpose: common Trace Memory Controller driver core covering ETB/ETF/ETR probe, miscdevice readout, crashdata exposure, capability discovery, and shared hardware helpers.
- Important symbols: shared hardware helpers (`tmc_wait_for_tmcready`, `tmc_flush_and_stop`, `tmc_enable_hw`, `tmc_disable_hw`, `tmc_get_memwidth_mask`), miscdevice file ops for live trace and crash trace, crashdata validation/preparation helpers, attribute groups for common TMC sysfs control, ETR capability setup (`tmc_etr_setup_caps`), reserved-memory discovery, and the central probe/remove paths `__tmc_probe()` / `__tmc_remove()`.
- Dependencies: `coresight-tmc.h` for type-specific helpers and register definitions, CoreSight registration/claim/sysfs helpers, miscdevice/file APIs, DMA/IOMMU support, OF reserved memory, ACPI, runtime PM/clocks, and crash-metadata helpers defined elsewhere.
- Integration role: decodes `CORESIGHT_DEVID` to determine ETB/ETF/ETR mode, installs the correct CoreSight ops table, registers `/dev` interfaces for trace retrieval, and optionally exposes reserved crash trace if metadata checks pass.
- Risks: crashdata integrity depends on metadata CRCs and address consistency; `__tmc_probe()` continues into crashdata handling even after some earlier errors because the final block is outside the main success path; live-read prepare/unprepare behavior is delegated by `config_type`, so type-specific code must stay aligned.
- Study notes: this file is mostly type-agnostic infrastructure. Actual capture/read programming for ETB/ETF/ETR is intentionally split into companion files.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-etf.c`
- Purpose: ETB/ETF-specific TMC operations for sink mode, link mode, perf AUX buffering, sysfs buffer handling, and panic-time crash sync.
- Important symbols: hardware enable/disable helpers for ETB circular-buffer mode and ETF FIFO mode, sysfs trace extraction `tmc_etb_get_sysfs_trace()`, sink/link ops (`tmc_enable_etf_sink*`, `tmc_disable_etf_sink`, `tmc_enable_etf_link`, `tmc_disable_etf_link`), perf buffer plumbing (`tmc_alloc_etf_buffer`, `tmc_set_etf_buffer`, `tmc_update_etf_buffer`), crash sync `tmc_panic_sync_etf()`, and read prepare/unprepare for `/dev` access.
- Dependencies: TMC core helpers from `coresight-tmc-core.c`, perf AUX infrastructure, `coresight-etm-perf.h`, spinlocks, circular-buffer math, and CoreSight claim/disclaim/path mode APIs.
- Integration role: supplies the `tmc_etb_cs_ops` and `tmc_etf_cs_ops` tables used by TMC core. It is where runtime mode semantics diverge: sysfs sink mode uses an allocated RAM buffer, perf mode streams into perf AUX pages, and ETF link mode behaves as a FIFO in a path.
- Risks: several paths rely on `csdev->refcnt`/`drvdata->reading` to exclude conflicting uses; snapshot vs non-snapshot perf handling changes truncation semantics; sysfs read/unprepare can restart hardware automatically, which makes buffer lifetime/state transitions subtle.
- Study notes: `tmc_update_etf_buffer()` is the key perf path. It flushes/stops hardware, copies out RAM contents into AUX pages, optionally inserts a barrier packet on wrap, then re-enables capture if the event remains active.
