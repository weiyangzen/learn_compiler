# Research: sources/bpf-next/drivers/powercap/intel_rapl_common.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/powercap/intel_rapl_common.c`
Purpose: shared Intel/AMD RAPL core that discovers per-package/per-domain power/energy controls, exposes them through `powercap`, optionally bridges energy counters into perf PMU, and preserves power-limit state across suspend. Important symbols: `rapl_package`, `rapl_domain`, `rapl_init_domains()`, `rapl_read_data_raw()`, `rapl_write_data_raw()`, `rapl_unit_xlate()`, `rapl_detect_domains()`, `rapl_package_register_powercap()`, PMU paths under `CONFIG_PERF_EVENTS`, and exported helpers such as `rapl_add_package*()`, `rapl_remove_package*()`, `rapl_package_add_pmu*()`.

Dependencies/integration: consumes interface-specific callbacks and tables from `struct rapl_if_priv` (`read_raw`, `write_raw`, `defaults`, primitive metadata), registers `powercap_zone_ops`/constraint ops with `powercap_sys`, uses CPU hotplug locking (`cpus_read_lock`), topology helpers, MSR feature checks, and suspend notifier hooks. Risks/study notes: many flows rely on correct primitive tables and per-domain register maps; PL/constraint index translation is sparse and can silently hide unsupported limits; TPMI/MSR/PSYS fixups alter primitive IDs; package removal frees memory from the package zone release path, so lifetime depends on unregister ordering; PMU uses a synthetic fixed scale (`2^-32 J`) and timer-based draining to avoid hardware counter wrap.
