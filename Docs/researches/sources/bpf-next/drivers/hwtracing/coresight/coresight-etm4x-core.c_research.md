# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-core.c

Source group: `group-001902-6cd675dfe77f`
Grouped report: `Docs/researches/groups/group-001902-6cd675dfe77f_research.md`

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
