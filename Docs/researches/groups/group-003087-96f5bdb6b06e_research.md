## `sources/bpf-next/drivers/platform/x86/intel/pmt/discovery.c`
Discovers Intel PMT feature tables from `intel_vsec` auxiliary resources, builds per-feature sysfs `kobject`s, and populates a global `pmt_feature_list` used by `intel_pmt_get_features()`. Key pieces are `feature_discovery_table`, `feature_table`, `pmt_feature_get_disc_table()`, `pmt_feature_get_feature_table()`, and the layout-driven sysfs types (`LAYOUT_RMID/WATCHER/COMMAND/CAPS_ONLY` via `feature_layout[]`/`pmt_feature_names[]` from `features.c`); integration is discovery driver probe plus exported feature lookup for telemetry consumers. Risks/study notes: malformed firmware data is mostly skipped, but duplicate detection references `disc_tbl->id` before validating it; resource sizing is checked, but attribute decoding relies on packed in-memory struct layout matching MMIO content.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/features.c`
Defines the PMT feature metadata tables: human-readable names in `pmt_feature_names[]`, layout classification in `feature_layout[]`, and capability-name tables (`pmt_cap_*`, `pmt_caps_*[]`) exported for sysfs decoding. It is pure data/configuration, depended on by discovery and any consumer needing stable feature naming/cap bit interpretation; the main maintenance risk is enum/table drift because IDs, layouts, and cap arrays must stay in lockstep with `intel_pmt_features.h`.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/telemetry.c`
Implements the PMT telemetry endpoint namespace on top of generic Intel PMT device creation, tracks endpoints in `telem_array`, exposes registration/read APIs (`pmt_telem_register_endpoint()`, `pmt_telem_read()`, `pmt_telem_read32()`), and enriches endpoints with feature flags via `intel_pmt_get_features()`. Dependencies are `intel_vsec`, PMT discovery, xarray/kref, and lower-level helpers like `intel_pmt_dev_create()`/`pmt_telem_read_mmio()`; integration role is the runtime endpoint service layer for other kernel clients and `intel_pmt_get_regions_by_feature()`. Risks/study notes: `ep->present` is checked before/after reads but removal races are only partially signaled with `-EPIPE`; early-client overlap filtering is hardware-specific and silently skips regions.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/telemetry.h`
Public header for the PMT telemetry ABI exposed to in-kernel consumers: endpoint enumeration, registration lifetime, endpoint metadata, and 32/64-bit MMIO read helpers. It depends only on opaque `struct device`/`struct telem_endpoint` and is the stable contract between `telemetry.c` and callers; study notes: comments clearly describe error handling and ownership, though `pmt_telem_read32()`’s doc string still says “Read qwords,” which is a documentation mismatch.

## `sources/bpf-next/drivers/platform/x86/intel/punit_ipc.c`
Provides a platform-driver-backed singleton interface to Intel P-Unit mailbox IPC, mapping required/optional BARs, optionally using an IRQ completion path, and exporting `intel_punit_ipc_command()` for BIOS/GT/ISP mailbox transactions. Important symbols are the register offsets/bitfields, `IPC_DEV`, `intel_punit_ipc_check_status()`, and ACPI ID `INT34D4`; this is a foundational dependency for older telemetry and other P-Unit clients. Risks/study notes: global `punit_ipcdev` means one-device assumptions are baked in, callers assume probe has happened, and timeout/error handling is coarse `-ETIMEDOUT`/`-EIO`.

## `sources/bpf-next/drivers/platform/x86/intel/rst.c`
Small ACPI/platform shim for Intel Rapid Start Technology exposing `wakeup_events` and `wakeup_time` sysfs files backed by firmware methods `GFFS/SFFS` and `GFTV/SFTV`. Integration is straightforward `platform_driver` + `device_create_file()` on ACPI companion device `INT3392`; study notes: this is essentially policy-free firmware plumbing, with risks limited to minimal validation, legacy `sprintf()` use in sysfs paths, and opaque ACPI error mapping to `-EINVAL`.

## `sources/bpf-next/drivers/platform/x86/intel/sdsi.c`
Implements Intel On Demand/SDSi mailbox access over Intel VSEC discovery, exposes binary sysfs files for `registers`, certificates, and provisioning, and handles GUID-versioned layout differences (`SDSI_GUID_V1/V2`). Key logic lives in `sdsi_map_mbox_registers()`, mailbox acquire/poll/read/write helpers, and visibility gating via `sdsi_battr_is_visible()` using feature bits read from device registers; integration role is privileged in-band provisioning/control. Risks/study notes: protocol handling is careful about packet sizing and ownership, but functionality heavily depends on firmware semantics; `struct sdsi_priv` contains unused/typo’d fields, and access-type/layout assumptions are encoded locally rather than abstracted.

## `sources/bpf-next/drivers/platform/x86/intel/smartconnect.c`
Minimal ACPI driver that probes `INT33A0`, checks `GAOS`, and calls `SAOS(0)` to disable Intel Smart Connect if enabled. It has no exported API and exists as one-shot firmware policy enforcement; main study note is that failure of `SAOS` is ignored after logging intent, so probe always succeeds unless the initial `GAOS` read fails.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/Kconfig`
Defines build-time switches for Intel Speed Select Technology support: user-facing `INTEL_SPEED_SELECT_INTERFACE` and helper `INTEL_SPEED_SELECT_TPMI`, with optional auto-selection of TPMI backend when `INTEL_TPMI` is enabled. This is configuration glue for a mixed MMIO/mailbox/TPMI subsystem; the main study point is that backend composition is intentionally split so legacy and TPMI paths can coexist.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/Makefile`
Build wiring for the Speed Select subsystem: common core plus MMIO, PCI mailbox, MSR mailbox, and TPMI objects gated by the two Kconfig symbols. Integration is conventional kernel object aggregation; study note is that `isst_if_common.o` is the central character-device frontend shared by all backends.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_common.c`
Core Speed Select userspace interface: registers `/dev/isst_interface`, multiplexes IOCTL families, caches CPU/package/PUnit mapping, validates mailbox/MSR operations, and persists set operations in a hash for resume replay. Important symbols are `punit_callbacks[]`, `isst_store_cmd()`, `isst_if_exec_multi_cmd()`, `isst_if_get_pci_dev()`, CPU hotplug setup, and command whitelists; dependencies are `uapi/linux/isst_if.h`, MSRs, PCI topology, and backend callback registration from the mailbox/MMIO/TPMI drivers. Risks/study notes: this file owns a lot of mutable global state, PCI-device caching is lifetime-sensitive, and correctness depends on whitelist tables staying aligned with hardware-supported commands.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_common.h`
Shared internal header defining device types, API versions, the callback registration contract `struct isst_if_cmd_cb`, and helper prototypes used by all ISST backends. Its integration role is architectural: it pins the common/frontend-backend split and the char-device IOCTL dispatch model; main risk is manual compatibility management because API versioning and callback semantics are not self-describing beyond comments.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mbox_msr.c`
Implements the legacy Skylake-X mailbox backend over `MSR_OS_MAILBOX_*`, executing commands on the target CPU via `smp_call_function_single()` and registering PM resume replay through `isst_resume_common()`. It depends on the common frontend for command validation/registration and on CPU-model matching for enablement; study notes: retry counts are tiny and tuned to expected latency, so slow firmware may surface as transient `-EBUSY`/`-ENXIO`, and security policy is the common whitelist plus `CAP_SYS_ADMIN` on set requests.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mbox_pci.c`
PCI config-space mailbox backend using device IDs `PCI_DEVICE_ID_INTEL_CFG_MBOX_DEVID_{0,1}`, serializing transactions with a per-device mutex and replaying state on resume. It integrates with the common char device through `isst_if_cdev_register(ISST_IF_DEV_MBOX, ...)` and uses `isst_if_get_pci_dev()` to resolve the mailbox device per logical CPU; risk/study note: firmware error reporting is reduced to generic `-ENXIO`, and backend registration/unregistration assumes one active mailbox provider for the common frontend slot.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mmio.c`
MMIO backend for Speed Select, mapping a P-unit MMIO window from PCI config values and serving aligned register reads/writes through the common IOCTL path. Important symbols are the per-device allowed ranges, `isst_if_mmio_rd_wr()`, and suspend/resume save-restore buffers; integration is PCI probe plus `ISST_IF_DEV_MMIO` callback registration. Risks/study notes: range validation only checks the overall min/max span, not holes between declared subranges, so addresses in the gap can be accessed if aligned.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi.c`
Thin auxiliary-bus wrapper for TPMI-backed SST, delegating almost all logic to `isst_tpmi_core.c` through `tpmi_sst_init()`, `tpmi_sst_dev_add()`, suspend/resume, and removal helpers. Its role is purely integration with the Intel VSEC/TPMI enumeration model; risk is low here, but initialization/teardown correctness depends entirely on core reference counting.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi_core.c`
Main TPMI SST backend that maps package/partition/power-domain MMIO layouts into the legacy ISST IOCTL ABI, parses TPMI SST headers, serves CP/PP/BF/TF queries and updates, and preserves state across suspend/resume. Important symbols include `tpmi_per_power_domain_info`, `tpmi_sst_struct`, `map_partition_power_domain_id()`, `get_instance()`, many `_read_*`/`_write_*` bitfield macros, `isst_if_def_ioctl()`, and the exported lifecycle helpers; dependencies are TPMI core APIs, platform package/partition metadata, common ISST frontend registration, and `uapi/linux/isst_if.h`. Risks/study notes: this file encodes a lot of spec layout knowledge directly in macros; `sst_add_perf_profiles()` returns success on allocation failure, and `tpmi_sst_dev_resume()` writes `saved_pp_control` using `power_domain_info->sst_base` instead of `pd_info->sst_base`, which looks like a real per-domain resume bug.

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi_core.h`
Internal lifecycle header for the TPMI SST core, exposing init/exit and per-auxdev add/remove/suspend/resume entry points. It is simple glue, but its existence marks the split between the auxiliary probe wrapper and the reusable TPMI SST implementation.

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/Kconfig`
Enables the older Intel SoC telemetry stack, gated on `X86_64`, `MFD_INTEL_PMC_BXT`, and `INTEL_PUNIT_IPC`. This is clearly Apollo Lake-era platform support rather than the newer PMT stack; study note is that dependencies reveal tight coupling to PMC and P-Unit IPC infrastructure.

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/Makefile`
Build definition for the legacy telemetry stack, splitting code into `core`, `pltdrv`, and `debugfs` modules under one `CONFIG_INTEL_TELEMETRY` umbrella. Integration is conventional and highlights the architecture: generic exported API, platform backend, and debugfs presentation.

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/core.c`
Generic API layer for the legacy SoC telemetry subsystem, exporting event-log and trace-verbosity helpers and storing the active platform backend in `telm_core_conf`. Important symbols are `struct telemetry_core_config`, `telemetry_set_pltdata()`, `telemetry_get_evtname()`, and the default no-op ops table; integration role is inter-module glue used by `pltdrv.c` and `debugfs.c`. Risks/study notes: default ops silently return zero/success-like values, so consumers rely on proper platform registration to get meaningful behavior.

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/debugfs.c`
Apollo Lake/Goldmont-focused debugfs frontend that decodes telemetry event logs into human-readable SoC state, power-gating, wake, and suspend statistics. It depends on the generic telemetry core API, PMC helpers, static per-platform event metadata tables, and PM notifiers; integration is a late init debugfs tree under `telemetry/`. Risks/study notes: decoding is rigidly table-driven for specific event IDs, several paths assume platform capabilities implicitly, and suspend accounting includes firmware-counter workarounds that are useful to study for hardware errata handling.

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/pltdrv.c`
Platform backend for the legacy telemetry core, using SCU IPC for IOSS and P-unit IPC for PSS to configure event collections, read SSRAM snapshots, and control trace verbosity. Key logic is in `telemetry_setup_*evtconfig()`, `telem_evtlog_read()`, and the `telm_pltops` callbacks registered through `telemetry_set_pltdata()`; dependencies are Intel PMC/SCU/P-unit subsystems plus static APL/GLK event maps. Risks/study notes: event setup updates IOSS and PSS sequentially without rollback, sample period defaults are hardcoded, and shared global `telm_conf` ties the backend to one active platform configuration.

## `sources/bpf-next/drivers/platform/x86/intel/tpmi_power_domains.c`
Builds CPU-to-TPMI power-domain mappings from `MSR_PM_LOGICAL_ID`, maintains per-domain `cpumask`s and a lookup hash, and exports helpers for translating between Linux CPU/package/die identifiers and P-unit domain/core numbering. Important symbols are `tpmi_cpu_info`, `tpmi_get_*()` exports, the hash table, and CPU hotplug online initialization; dependencies are CPU topology, MSR access, and supported CPU-model matching. Risks/study notes: there is no offline callback, so masks/hash entries can go stale across CPU hot-remove, and `tpmi_get_linux_cpu_number()` ignores `punit_thread_id`, returning the first matching core entry on SMT systems.

## `sources/bpf-next/drivers/platform/x86/intel/tpmi_power_domains.h`
Public header for TPMI power-domain mapping helpers, exposing CPU/core/domain translation and cpumask lookup APIs. It is a small but important cross-module contract for TPMI-aware platform code; study note is that the API surface is intentionally minimal and CPU-centric.

## `sources/bpf-next/drivers/platform/x86/intel/turbo_max_3.c`
Legacy non-HWP Intel Turbo Boost Max 3.0 enumerator that queries favored-core priority through `MSR_OC_MAILBOX` on CPU online and enables scheduler ITMT support when asymmetric priorities are observed. It depends on CPU model matching, CPU hotplug, and scheduler ITMT hooks; integration role is discovery-only, not runtime control. Risks/study notes: mailbox polling uses only two retries, so slow firmware may suppress ITMT enablement, and the file is built as init-time logic with no explicit teardown path.

## `sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/Kconfig`
Configuration menu for Intel uncore frequency control, with a primary user-facing symbol and an optional TPMI backend symbol auto-selected when `INTEL_TPMI` is enabled. It frames the subsystem as server-platform focused RING/LLC control rather than client telemetry.

## `sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/Makefile`
Build rules for uncore frequency support: main driver object, common sysfs/helper object, and optional TPMI backend object. Integration note: the separate `intel-uncore-frequency-common` object indicates a shared frontend/backend pattern similar to the ISST code.

## `sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-common.c`
Shared uncore-frequency sysfs layer that creates the `intel_uncore_frequency` root, manages per-domain/package attribute groups, and delegates actual hardware access to backend-provided `uncore_read`/`uncore_write` callbacks. Important symbols are `struct uncore_data`, `uncore_freq_common_init()`, `uncore_freq_add_entry()`, and the dynamic attribute setup for frequency and effective-latency-control knobs; dependencies are CPU sysfs root, IDA, and whatever backend registers the callbacks. Risks/study notes: callback pointers are global, so multiple backend initializations overwrite one another; attribute exposure is capability-probed by calling the backend read path, and boolean parsing for `elc_high_threshold_enable` writes through a casted `unsigned int` buffer.

## `sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-common.h`
Internal header defining `struct uncore_data`, uncore agent bit masks, supported attribute indices, and frontend/backend lifecycle APIs. It is the structural ABI for all uncore frequency backends; the main maintenance risk is manual size/synchronization, especially `uncore_attrs[15]` and the large embedded attribute set that must stay consistent with `uncore-frequency-common.c`.
