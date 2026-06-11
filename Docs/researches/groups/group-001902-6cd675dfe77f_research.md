## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm-perf.c`
- Purpose: implements the CoreSight ETM perf PMU front-end, wiring perf AUX buffers to CoreSight ETM sources and sinks.
- Important symbols: `etm_pmu`, `etm_perf_up`, per-CPU `etm_ctxt`, per-CPU `csdev_src`, `struct etm_event_data`, `etm_setup_aux()`, `etm_event_start()/stop()/pause()`, `etm_addr_filters_validate()/sync()`.
- Configuration surface: exposes PMU `format/`, `sinks/`, and `events/` sysfs groups. `GEN_PMU_FORMAT_ATTR()` fields map perf `attr.config*` bits to ETM options such as `cycacc`, `timestamp`, `retstack`, `sinkid`, and ETMv4-only fields like `contextid*`, `configid`, `preset`, `branch_broadcast`, `cc_threshold`.
- Dependencies: perf AUX APIs, CoreSight path/sink/source ops, CoreSight trace ID allocator, and CoreSight system configuration (`cscfg_*`).
- Integration role: `etm_setup_aux()` resolves sinks/configs, builds per-CPU source→sink paths, allocates one sink buffer, and records the path array in `event_data`. Start/stop code then binds perf handles to those paths and enables/disables the actual ETM source through driver callbacks.
- Concurrency/lifetime design: `event_data` is stored both in perf AUX and in per-CPU `etm_ctxt` because sink IRQ paths may end/clear the perf handle before ETM stop runs. Cleanup is deferred via `schedule_work()` in `etm_free_aux()` so sink buffer/path teardown happens outside IRQ context.
- Risks: some CPUs are silently removed from the session mask if no ETM, no sink, or no AUX pause support exists; tracing may appear partial rather than fully failing. Start/stop paths are race-sensitive around `handle->event`, so sink drivers must keep `update_buffer()` and IRQ closeout consistent.
- Study notes: hashed sink/config IDs are surfaced through sysfs and later matched by perf attributes; address filters are translated from perf generic filters into ETM-specific `etm_filters` and then consumed by ETM3.x/ETM4.x drivers.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm-perf.h`
- Purpose: shared perf-facing definitions for ETM drivers.
- Important symbols: `ETM_ADDR_CMP_MAX`, `ATTR_CFG_FLD_*` bitfield layout macros, `struct etm_filter`, `struct etm_filters`, `struct etm_event_data`, and `etm_perf_sink_config()`.
- Configuration ABI: the `ATTR_CFG_FLD_*` macros define how perf `attr.config`, `config2`, and `config3` encode ETM options. This is the contract behind the PMU `format/` attributes.
- Dependencies: `coresight-priv.h`, perf AUX handle access, and the ETM address-type enum from CoreSight internals.
- Integration role: ETM3.x and ETM4.x drivers consume `event->hw.addr_filters` as `struct etm_filters`; perf core alloc/setup code in `coresight-etm-perf.c` allocates and fills these objects.
- Risks: field positions are effectively userspace ABI; changing them would break perf tooling. `etm_event_data` owns per-CPU path pointers and sink config lifetime, so misuse can leak or double-free sink state.
- Study notes: `contextid1` and `contextid2` are intentionally separate fields; `contextid` compatibility behavior is implemented in the `.c` file, not here.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm.h`
- Purpose: common ETM3/PTM register definitions, mode bits, and driver-private structs for the ETM3.x implementation.
- Important symbols: register offsets like `ETMCR`, `ETMCCR`, `ETMTRACEIDR`; control bits like `ETMCR_TIMESTAMP_EN`, `ETMCR_RETURN_STACK`; `struct etm_config`; `struct etm_drvdata`; access helpers `etm_writel()` and `etm_readl()`.
- Dependencies: CoreSight private infrastructure, optional CP14 register access helpers, Linux MMIO accessors.
- Integration role: `struct etm_config` is the in-memory image programmed by the ETM3.x core driver and edited by the ETM3.x sysfs interface. `struct etm_drvdata` ties hardware access, capability discovery, trace ID state, and configuration together.
- ABI/tooling relevance: register constants and bitfields are the hardware programming contract for ETM3/PTM blocks.
- Risks: dual access path (`use_cp14` vs MMIO) means ordering/barrier rules matter; the helpers log invalid CP14 accesses but otherwise continue. `ETM_MODE_ALL` includes external mode bits from shared CoreSight headers, so callers must understand the wider mode namespace.
- Study notes: `etm_set_default()`, `etm_config_trace_mode()`, and `get_etm_config()` are declared here and form the main policy hooks used by ETM3.x core/sysfs code.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm3x-core.c`
- Purpose: ETM3.3/3.5/PTM1.x CoreSight source driver, including probe, capability discovery, enable/disable flows, perf hookup, sysfs hookup, hotplug, and runtime PM.
- Important symbols: `etmdrvdata[NR_CPUS]`, hotplug states `hp_online`, `etm_enable_hw()/disable_hw()`, `etm_parse_event_config()`, `etm_enable_perf()`, `etm_enable_sysfs()`, `etm_probe()`.
- Dependencies: AMBA bus, CoreSight framework, perf PMU integration (`etm_perf_symlink()`), trace ID allocator, runtime PM/clock control.
- Integration role: registers a CoreSight source device per CPU, links it into the perf PMU namespace as `cpuN`, and services `source_ops` callbacks invoked by `coresight-etm-perf.c`.
- Configuration logic: `etm_set_default()` seeds a full-trace setup; `etm_parse_event_config()` converts perf bits into ETM3 register programming, including cycle accounting, timestamps, return stack, and kernel/user exclusion via address comparators.
- Hardware bring-up: `etm_init_arch_data()` reads `ETMIDR`, `ETMCCR`, `ETMCCER` and derives comparator/counter/context-ID capacities. Enable/disable sequences carefully manage OS lock, power-up/down bits, programming mode, and claim/disclaim.
- Risks: hotplug and sysfs enablement depend on cross-CPU calls so programming happens on the target CPU while powered. Trace ID release is intentionally delayed for perf and preserved across sysfs sessions until reset, which is subtle but important for decoder stability.
- Study notes: `boot_enable` is a module parameter, not a persistent config store. `etm_disable_perf()` powers down immediately and leaves trace ID release to perf AUX cleanup.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm3x-sysfs.c`
- Purpose: sysfs control surface for ETM3.x configuration and register inspection.
- Important symbols: `DEVICE_ATTR_*` handlers for mode bits, trigger/enable events, FIFO level, address comparators, counters, sequencer, context ID filtering, sync frequency, timestamp event, `traceid`, and `cpu`.
- Dependencies: `struct etm_drvdata`/`etm_config` from `coresight-etm.h`, runtime PM, PID namespace checks, CoreSight helper macros for management-register exposure.
- Integration role: edits the same `drvdata->config` that `etm_enable_hw()` later programs into hardware for sysfs sessions.
- Safety checks: comparator indices and types are validated; range comparators must use even indices; context-ID operations are blocked outside the initial PID namespace to avoid confusing/leaky namespace-visible PIDs.
- Runtime reads: some attributes read cached config when tracing is disabled and live hardware when enabled, e.g. `cntr_val` and `seq_curr_state`.
- Risks: many store paths update config fields directly without runtime hardware programming; users must understand they are staging config for the next enable, not necessarily changing live hardware. Mixed use of plain `sprintf()` and locking discipline is older-style kernel sysfs code.
- Study notes: the `mgmt` attribute group exposes selected raw ETM registers for inspection, complementing the higher-level config attributes.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-cfg.c`
- Purpose: bridges generic CoreSight configuration features (`cscfg`) into ETMv4 driver config storage.
- Important symbols: `etm4_cfg_map_reg_offset()`, `etm4_cfg_load_feature()`, `etm4_cscfg_register()`, mapping macros `CHECKREG` and `CHECKREGIDX`.
- Dependencies: ETMv4 driver config layout, CoreSight configuration framework types like `cscfg_feature_csdev` and `cscfg_regval_csdev`.
- Integration role: validates a feature’s requested register offsets and converts them into pointers into `drvdata->config`, so generic config-loading code can patch ETM config state safely.
- Access policy: only a constrained set of trace-capture-control registers is mappable; driver-reserved or unsafe offsets are rejected with `-EINVAL`.
- Risks: offset decoding is dense and hardware-layout dependent. A bad mapping here would redirect feature writes into the wrong config field rather than directly into hardware, so review of index/mask math matters.
- Study notes: this file does not program hardware; it only prepares feature-to-config bindings. Actual programming still happens in `coresight-etm4x-core.c`.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-cfg.h`
- Purpose: ETMv4-specific config-framework constants and registration prototype.
- Important symbols: `ETM4_CFG_RES_*` resource IDs and `etm4_cscfg_register()`.
- Dependencies: generic CoreSight config headers plus `coresight-etm4x.h`.
- Integration role: gives the ETMv4 config ecosystem stable resource identifiers and exposes the entry point used during ETMv4 device registration.
- Risks: resource IDs are effectively shared protocol values between config descriptions and the ETMv4 driver.
- Study notes: small header, but it is the public seam between the ETMv4 driver and the generic CoreSight configuration subsystem.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-core.c`
- Purpose: main ETMv4/ETE CoreSight source driver. Handles probe for MMIO and sysreg-backed devices, capability discovery, perf/sysfs enablement, CPU hotplug, power-management save/restore, and config-feature registration.
- Important symbols: `etmdrvdata[NR_CPUS]`, `pm_save_enable`, `delayed_probe`, `etm4_init_arch_data()`, `etm4_parse_event_config()`, `etm4_enable_hw()/disable_hw()`, `etm4_enable_trace_unit()/disable_trace_unit()`, `etm4_set_event_filters()`, `etm4_cscfg_register()`.
- Access model: supports both memory-mapped and system-register access. `etm4_init_csdev_access()` chooses MMIO first if available, otherwise sysreg/ETE accessors.
- Capability discovery: `etm4_init_arch_data()` reads `TRCIDR*` and related registers to populate comparator counts, resource counts, context/VMID widths, timestamp/cycle-count support, Q element support, branch broadcast support, and more. It also detects OS lock model and FEAT_TRF support.
- Perf integration: `etm4_parse_event_config()` translates perf format bits into ETMv4 config, including cycle counting, timestamp generation via spare counters/resource selectors, context ID / VMID, return stack, branch broadcast, address filters, and optional `cscfg` presets.
- Integration role: registers each CPU ETM/ETE as a CoreSight source, adds perf PMU symlinks, optionally registers config features, and provides `pause_perf`/`resume_perf` callbacks used by perf AUX pause support.
- Power/hotplug: supports CPU PM save/restore for self-hosted tracing, hotplug re-enable/disable, and delayed probe when the target CPU is offline during discovery.
- Risks: this is highly stateful code with many ordering/barrier requirements around `TRCPRGCTLR`, `TRCSTATR`, OS lock, and TRFCR. Timestamp auto-configuration can fail with `-ENOSPC` when counters/resource selectors are exhausted. Perf and sysfs modes intentionally differ in trace ID/config release behavior.
- Study notes: ETE is treated as a sibling architecture with overlapping but not identical register visibility. There is explicit support for implementation-defined quirks such as HiSilicon core-commit handling and the `ccitmin` erratum workaround.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-sysfs.c`
- Purpose: extensive sysfs configuration and inspection interface for ETMv4/ETE trace units.
- Important symbols: mode/config attributes (`mode`, `event`, `syncfreq`, `cyc_threshold`, `bb_ctrl`), comparator programming (`addr_*`), start/stop and PE comparator controls, sequencer/counter/resource selector controls, context/VMID comparators, `trctraceid`, `ts_source`, and management register groups.
- Dependencies: `struct etmv4_drvdata`/`etmv4_config`, runtime PM, PID namespace helpers, CoreSight config reset hooks, cross-CPU register reads.
- Integration role: edits the ETMv4 in-memory config used by sysfs tracing sessions and exposes raw management/ID registers in grouped sysfs directories (`mgmt`, `trcidr`).
- Notable behavior: `reset_store()` fully clears staged config, resets feature state via `cscfg_csdev_reset_feats()`, and releases the sysfs trace ID. `addr_range_store()` can mark a range include/exclude, tied to `ETM_MODE_EXCLUDE` if no explicit flag is supplied.
- Safety checks: many attributes validate hardware capability bits before accepting writes. Context-ID and VMID operations are blocked outside the init PID namespace.
- Raw register access: `coresight_etm4x_reg_show()` performs a cross-CPU call so register reads happen on the target CPU while powered; visibility filtering hides unsupported registers depending on ETM4x vs ETE and MMIO vs sysreg access.
- Risks: user-facing config space is large and stateful; incompatible combinations can be staged across multiple attributes before enable time. `addr_instdatatype_store()` only visibly handles `"instr"` in this excerpt, so non-instruction types may require code outside the shown path or remain unsupported here.
- Study notes: this file is the clearest map of what the driver considers tunable at runtime versus what is fixed/read-only capability data.
