## `sources/bpf-next/drivers/accessibility/speakup/spk_types.h`
- Purpose: central Speakup type/enum header. It defines the variable ID/type namespace, per-console reading state, synth driver ABI, and small shared structs like `bleep` and `speakup_info_t`.
- Important symbols: `enum var_id_t` is order-sensitive (`SPELL_DELAY` onward is called out as externally depended on); `struct spk_synth` is the main synth driver contract; `struct spk_io_ops` abstracts serial/device I/O; `module_spk_synth()` wraps synth module registration.
- Dependencies/integration: tied to Linux VT/TTY, sysfs, device model, locking, and low-level I/O headers. The macros like `spk_x`, `spk_pos`, `spk_shut_up` assume a global `speakup_console[]` indexed by `vc->vc_num`.
- Risks/study notes: enum ordering is ABI-like inside Speakup; the console-state access macros hide global shared state and make call-site locking assumptions easy to miss. `struct spk_synth` is the main object to study before reading synth implementations.

## `sources/bpf-next/drivers/accessibility/speakup/synth.c`
- Purpose: runtime core for Speakup synthesizers. It owns synth registration, active synth selection, buffering/flush behavior, timer-triggered wakeups, UTF-8 ingestion, and default synth variable setup.
- Important symbols: global `synth`, `speakup_info`, `synth_time_vars[]`, `_spk_do_catch_up()`, `synth_init()/synth_add()/synth_remove()/synth_release()`, `synth_write()/synth_writeu()/synth_printf()`, and indexing helpers like `synth_insert_next_index()`.
- Dependencies/integration: depends on synth-buffer helpers, `speakup_event`, `speakup_task`, variable registration from `varhandlers.c`, sysfs attribute groups from each synth, and `spk_mutex`/`speakup_info.spinlock` for lifecycle and buffer coordination.
- Risks/study notes: concurrency is central here: synth lifetime is mutex-protected while buffer/catch-up flow is spinlock-protected. The UTF-8 path is permissive and BMP-only (`value < 0x10000`), with minimal validation. `do_synth_init()` both probes hardware and mutates global variable defaults, so synth switching is stateful rather than purely pluggable.

## `sources/bpf-next/drivers/accessibility/speakup/thread.c`
- Purpose: Speakup worker thread loop. It waits for queued speech or pending tones, invokes synth catch-up, and restarts stopped TTYs.
- Important symbols: exported waitqueue `speakup_event`, `speakup_thread()`, local `our_sound`, and the combined wake condition over `kthread_should_stop()`, pending bleep state, synth liveness, flush state, and synth-buffer emptiness.
- Dependencies/integration: consumes `speakup_info.spinlock`, global `spk_unprocessed_sound`, active `synth`, synth-buffer helpers, and `speakup_start_ttys()`.
- Risks/study notes: the thread intentionally drops `spk_mutex` around `schedule()` and lets synth callbacks take the spinlock themselves. This file is small but is the scheduler boundary for Speakup, so understanding its wake predicates helps explain latency and flush behavior.

## `sources/bpf-next/drivers/accessibility/speakup/utils.h`
- Purpose: userspace helper header for Speakup utilities, providing a simple keyword hash table, file-open/error helpers, and parsing support.
- Important symbols: `struct st_key`, global tables/state (`key_table`, `extra_keys`, `infile`, `filename`, `lc`), and inline helpers `open_input()`, `oops()`, `hash_name()`, `find_key()`, `add_key()`.
- Dependencies/integration: uses `FILE *`, `fopen()`, `fprintf()`, `strdup()`, and character classification; this is not kernel code despite living under the driver tree.
- Risks/study notes: this header defines storage, not just declarations, so it is meant for single-TU inclusion. It also relies on libc symbols beyond `<stdio.h>` being available from includers. `hash_name()` lowercases in place, so callers give up original casing.

## `sources/bpf-next/drivers/accessibility/speakup/varhandlers.c`
- Purpose: Speakup variable registry and mutators. It maps `var_id_t` to metadata, initializes default values, and applies numeric/string/punctuation updates.
- Important symbols: `var_headers[]`, lazily built `var_ptrs[]`, `punc_vars[]`, `speakup_register_var()`, `spk_get_var_header()`, `spk_get_var()`, `spk_set_num_var()`, `spk_set_string_var()`, `spk_set_mask_bits()`.
- Dependencies/integration: bridges global Speakup variables (`spk_spell_delay`, `spk_punc_mask`, `spk_chartab`, string buffers) with per-synth `struct var_t` definitions. Numeric updates may call `synth->synth_adjust()` or emit synth command strings via `synth_printf()`.
- Risks/study notes: initialization is lazy and shared; callers implicitly depend on `speakup_register_var()` having populated `var_ptrs[]`. `spk_set_num_var()` mixes policy, state mutation, and device I/O. `spk_set_string_var()` uses raw `strcpy()`, so correctness depends on external buffer sizing.

## `sources/bpf-next/drivers/acpi/Kconfig`
- Purpose: ACPI feature matrix for the kernel. It defines the top-level `ACPI` option, architecture gates, helper booleans, and many driver/library/module toggles.
- Important symbols/configuration: `menuconfig ACPI`, large dependency fan-out (`select` of `PNP`, `FIRMWARE_TABLE`, `CRC32`, etc.), major suboptions like `ACPI_PROCESSOR`, `ACPI_THERMAL`, `ACPI_CONFIGFS`, `ACPI_PFRUT`, `ACPI_PCC`, `ACPI_FFH`, `ACPI_MRRM`, and nested `source` inclusions.
- Dependencies/integration: this file controls which `drivers/acpi/*` objects build and whether they are built-in or modules. Several options are arch-specific or depend on subsystems like `THERMAL`, `PCC`, `DEBUG_FS`, `MEMORY_HOTPLUG`.
- Risks/study notes: defaults are intentionally broad on x86. Some options expose high-privilege firmware interfaces (`ACPI_CONFIGFS`, debugger, table override), and several toggles are pure infrastructure booleans consumed by other ACPI code rather than end-user visible features.

## `sources/bpf-next/drivers/acpi/Makefile`
- Purpose: build wiring for the ACPI core and drivers.
- Important symbols/configuration: `ccflags-$(CONFIG_ACPI_DEBUG) += -DACPI_DEBUG_OUTPUT`, custom DSDT dependency on `tables.o`, monolithic `acpi-y` core composition, and many `obj-$(CONFIG_...)` selectors for optional drivers/subdirs.
- Dependencies/integration: mirrors `Kconfig`; `acpi.o` aggregates core sources while selected leaf drivers build as separate modules or built-in objects. `processor.o`, `fan.o`, and `video.o` are multi-object modules with their own `*-objs` lists.
- Risks/study notes: `CONFIG_ACPI_CUSTOM_DSDT_FILE` affects `tables.o` build inputs directly. This file is the quickest map from config symbol to source object.

## `sources/bpf-next/drivers/acpi/ac.c`
- Purpose: ACPI AC adapter driver exposing mains state through the power-supply subsystem.
- Important symbols: `struct acpi_ac`, `_PSR` read in `acpi_ac_get_state()`, `get_ac_property()`, notify callback `acpi_ac_notify()`, DMI quirks `thinkpad_e530_quirk()` and `ac_only_quirk()`, and platform driver `acpi_ac_driver`.
- Dependencies/integration: integrates ACPI device notifications with `power_supply_register()`, ACPI netlink/notifier chains, and PM resume handling. Matches `ACPI0003`.
- Risks/study notes: firmware quirks are explicit: one path forces “always online”, another adds a delay before reading state after AC events. The driver is intentionally simple: state is refreshed on demand and on notifications, not continuously cached with elaborate synchronization.

## `sources/bpf-next/drivers/acpi/acpi_adxl.c`
- Purpose: implements the ACPI DSM-based ADXL address translation interface, exposing memory-address component names and decode results to other kernel code.
- Important symbols: fixed path `\\_SB.ADXL`, DSM GUID/revision/function IDs, `adxl_dsm()`, exported `adxl_get_component_names()` and `adxl_decode()`, globals `params`, `adxl_count`, `adxl_component_names`.
- Dependencies/integration: depends on `_DSM` under a fixed ACPI node and the public `<linux/adxl.h>` API. It initializes at `subsys_initcall()`, so consumers can query decoded address components later.
- Risks/study notes: component-name strings are not copied; the code keeps the ACPI package object alive globally via `params`. `adxl_decode()` assumes returned package element types are usable integers and only checks package count consistency.

## `sources/bpf-next/drivers/acpi/acpi_apd.c`
- Purpose: ACPI scan handler that turns certain firmware-described devices into platform devices, optionally attaching fixed clocks and built-in properties.
- Important symbols: `struct apd_device_desc`, `struct apd_private_data`, `acpi_apd_setup()`, architecture/vendor-specific descriptor tables, `fch_misc_setup()`, `acpi_apd_create_device()`, and `acpi_apd_init()`.
- Dependencies/integration: uses `acpi_create_platform_device()` from the ACPI core, fixed-clock registration, and `acpi_scan_add_handler()`. IDs map ACPI HIDs to descriptor payloads stored in `driver_data`.
- Risks/study notes: it is mostly glue, but error-path hygiene matters. `fch_misc_setup()` has visible cleanup asymmetry around resource-list handling on early returns. Device descriptors are a compact lookup table worth scanning before looking at specific platform-device consumers.

## `sources/bpf-next/drivers/acpi/acpi_configfs.c`
- Purpose: exposes ACPI table loading/unloading through configfs, restricted to SSDTs.
- Important symbols: `struct acpi_table`, binary attribute `aml`, metadata attributes (`signature`, `length`, `oem_id`, etc.), `acpi_table_aml_write()`, `acpi_load_table()`, `acpi_unload_table()`, and configfs item/group types.
- Dependencies/integration: gated by `CONFIG_ACPI_CONFIGFS`, integrates with Linux lockdown (`security_locked_down(LOCKDOWN_ACPI_TABLES)`), configfs, and ACPICA dynamic table load/unload APIs.
- Risks/study notes: only `SSDT` signatures are accepted and header length must match payload size. Lifecycle is delicate: table unload happens on item drop, and ownership/freeing depends on configfs item lifetime; there is no explicit custom release hook visible here.

## `sources/bpf-next/drivers/acpi/acpi_dbg.c`
- Purpose: userspace bridge for the ACPICA AML debugger, exposing `/sys/kernel/debug/acpi/acpidbg` as a bidirectional command/log channel.
- Important symbols: `struct acpi_aml_io`, open-state flags (`ACPI_AML_*`), circular-buffer helpers, `acpi_aml_write_log()`, `acpi_aml_read_cmd()`, debugger thread creation, file ops, and registered `acpi_debugger_ops`.
- Dependencies/integration: depends on debugfs, ACPICA debugger callbacks, waitqueues, mutexes, and a single-reader model where opening the read side initializes the debugger thread.
- Risks/study notes: this is a state-machine-heavy file with multiple user/kernel producer-consumer paths. Fixed `PAGE_SIZE` ring buffers and `EAGAIN`/wait retries are central. Study the open/close path first; it defines all concurrency guarantees for the rest of the file.

## `sources/bpf-next/drivers/acpi/acpi_extlog.c`
- Purpose: x86 extended MCA error-log driver. It locates firmware eMCA log structures, maps them, and feeds decoded CPER records into printk, tracepoints, PCIe AER, and CXL handlers.
- Important symbols: `struct extlog_l1_head`, DSM UUID/path discovery in `extlog_get_l1addr()`, `extlog_elog_entry_check()`, notifier `extlog_mce_dec`, `extlog_print()`, and init-time memory-region mapping in `extlog_init()`.
- Dependencies/integration: tightly coupled to x86 MCE, APEI/CPER, EDAC/RAS, optional PCIe AER and CXL error plumbing, and firmware-exposed memory ranges.
- Risks/study notes: highly firmware-dependent; any region conflict or malformed header disables the feature. The section-type dispatch is worth reading carefully. One visible logic point to verify later is `extlog_cxl_cper_handle_prot_err()`, where the validity predicate is used as an early-return gate.

## `sources/bpf-next/drivers/acpi/acpi_ffh.c`
- Purpose: installs the ACPI Fixed Function Hardware OperationRegion handler and delegates actual work to architecture-provided hooks.
- Important symbols: weak hooks `acpi_ffh_address_space_arch_setup()` and `acpi_ffh_address_space_arch_handler()`, generic wrappers `acpi_ffh_address_space_setup()/handler()`, and `acpi_init_ffh()`.
- Dependencies/integration: ties ACPICA address-space handling to arch code via the `ACPI_ADR_SPACE_FIXED_HARDWARE` handler.
- Risks/study notes: the generic layer is intentionally thin. If no architecture overrides the weak symbols, all operations return `-EOPNOTSUPP`; debugging usually has to continue in arch-specific code, not here.

## `sources/bpf-next/drivers/acpi/acpi_fpdt.c`
- Purpose: parses the Firmware Performance Data Table and exposes boot/suspend/resume timing records in sysfs, plus raw subtable binaries.
- Important symbols: local FPDT/FBPT/S3PT record structs, `FPDT_ATTR` macro-generated attributes, `fpdt_process_subtable()`, `record_resume/record_suspend/record_boot`, and `fs_initcall(acpi_init_fpdt)`.
- Dependencies/integration: reads the ACPI `FPDT` table, maps physical subtables, creates sysfs groups under `acpi_kobj`, and publishes raw subtable contents via bin attributes.
- Risks/study notes: record pointers are kept into permanently mapped subtable memory. Cleanup on intermediate errors is partial, and the first header mapping path has a visible unmap gap on signature mismatch. Good study target if raw-table-to-sysfs exposure behavior matters.

## `sources/bpf-next/drivers/acpi/acpi_ipmi.c`
- Purpose: implements ACPI IPMI OperationRegion support by routing AML-originated IPMI requests through the kernel IPMI stack.
- Important symbols: `struct acpi_ipmi_device`, `struct acpi_ipmi_msg`, global `driver_data`, request/response buffer format `struct acpi_ipmi_buffer`, watcher callbacks `ipmi_register_bmc()/ipmi_bmc_gone()`, `acpi_ipmi_space_handler()`, and exported `acpi_wait_for_acpi_ipmi()`.
- Dependencies/integration: binds ACPICA address-space handling (`ACPI_ADR_SPACE_IPMI`) to IPMI SMI watcher discovery, IPMI user interfaces, completions, and per-request message tracking lists.
- Risks/study notes: concurrency and lifetime are nontrivial because outstanding messages outlive the AML caller until completion. Two visible logic points merit scrutiny: `ipmi_bmc_gone()` matches `!= iface` rather than `== iface`, and `ipmi_msg_handler()` assigns `msg->recv_type = IPMI_RESPONSE_RECV_TYPE` before checking it.

## `sources/bpf-next/drivers/acpi/acpi_lpat.c`
- Purpose: parses the ACPI `LPAT` package into a conversion table and provides raw↔temperature interpolation helpers.
- Important symbols: exported `acpi_lpat_raw_to_temp()`, `acpi_lpat_temp_to_raw()`, `acpi_lpat_get_conversion_table()`, and `acpi_lpat_free_conversion_table()`.
- Dependencies/integration: depends on device AML method `LPAT` and the public `<acpi/acpi_lpat.h>` interface so other drivers can convert thermal sensor values.
- Risks/study notes: interpolation assumes well-formed monotonic segments but does not guard against zero deltas, so malformed tables can divide by zero. `raw_to_temp()` handles increasing or decreasing raw ranges; `temp_to_raw()` is stricter and only searches increasing temperature intervals.

## `sources/bpf-next/drivers/acpi/acpi_lpit.c`
- Purpose: parses the Low Power Idle Table and exposes residency counters via sysfs, plus exports the system-memory residency-counter address.
- Important symbols: `struct lpit_residency_info`, separate `residency_info_mem`/`residency_info_ffh`, `lpit_read_residency_counter_us()`, `lpit_update_residency()`, `lpit_process()`, and `acpi_init_lpit()`.
- Dependencies/integration: uses ACPI LPIT contents, `cpu_subsys` root device, sysfs `cpuidle` group, MMIO reads or MSR reads depending on address space, and `tsc_khz` as a fallback frequency source.
- Risks/study notes: only the first suitable memory-backed and first FFH-backed entries are used. There is no explicit guard against zero-length LPIT entries in the walk loop, so malformed firmware could trap the parser. No teardown is visible because this is init-time global setup.

## `sources/bpf-next/drivers/acpi/acpi_memhotplug.c`
- Purpose: ACPI memory hotplug scan handler for `PNP0C80` devices. It discovers memory ranges from `_CRS`, registers memory groups, adds/removes memory, and binds memory blocks back to the ACPI device.
- Important symbols: `struct acpi_memory_info`, `struct acpi_memory_device`, `acpi_memory_get_resource()`, `acpi_memory_enable_device()`, `acpi_memory_remove_memory()`, `acpi_memory_hotplug_init()`, and boot param `acpi_no_memhotplug`.
- Dependencies/integration: wired into ACPI scan/hotplug, memory hotplug core (`__add_memory`, `__remove_memory`, memory groups), NUMA node selection, and ACPI device binding helpers.
- Risks/study notes: rollback is intentionally incomplete; the source comments explicitly note partial hot-add cannot be fully undone. Resource coalescing only merges adjacent ranges with identical cache/write-protect attributes.

## `sources/bpf-next/drivers/acpi/acpi_mrrm.c`
- Purpose: parses the ACPI MRRM table and exports discovered memory ranges plus local/remote region IDs via sysfs under `acpi/memory_ranges`.
- Important symbols: `max_mem_region`, exported `acpi_mrrm_max_mem_region()`, internal `struct mrrm_mem_range_entry`, `acpi_parse_mrrm()`, `RANGE_ATTR` helpers, `add_boot_memory_ranges()`, and `device_initcall(mrrm_init)`.
- Dependencies/integration: depends on new ACPI MRRM table definitions, node discovery via zone intersection, and sysfs object creation under `acpi_kobj`.
- Risks/study notes: missing region IDs are stored into `u8` fields using `-1`, so user-visible output will read as `255`, not `-1`. Table walking trusts entry lengths aggressively; malformed firmware would be high-risk here.

## `sources/bpf-next/drivers/acpi/acpi_pad.c`
- Purpose: ACPI Processor Aggregator driver. It idles a requested number of CPUs by spawning RT kernel threads that repeatedly execute `MWAIT`, with sysfs controls for idle percentage and round-robin period.
- Important symbols: `power_saving_mwait_init()`, `power_saving_thread()`, `round_robin_cpu()`, `set_power_saving_task_num()`, `_PUR` evaluation in `acpi_pad_pur()`, notification handling via `_OST`, and sysfs attrs `idlecpus`, `idlepct`, `rrtime`.
- Dependencies/integration: x86-only in practice, depends on MWAIT/CPUID/TSC behavior, ACPI `ACPI000C` notifications, platform driver registration, and CPU topology helpers.
- Risks/study notes: this is performance/power-policy code with real-time threads and low-level idle instructions, so small logic changes are system-wide. It also marks TSC unstable in some cases, which can affect unrelated timing subsystems.

## `sources/bpf-next/drivers/acpi/acpi_pcc.c`
- Purpose: installs the ACPI PCC OperationRegion handler and routes AML buffer accesses over PCC mailbox channels.
- Important symbols: `struct pcc_data`, `pcc_rx_callback()`, `acpi_pcc_address_space_setup()`, `acpi_pcc_address_space_handler()`, `pcc_ctx`, and `acpi_init_pcc()`.
- Dependencies/integration: bridges ACPICA `ACPI_ADR_SPACE_PLATFORM_COMM` to the PCC mailbox layer (`pcc_mbox_request_channel`, `mbox_send_message`, completions, shared memory buffers).
- Risks/study notes: the handler ignores `addr`/`bits` and always copies `ctx.length` bytes to and from shared memory, so the model is whole-buffer command exchange rather than fine-grained field access. Timeout policy is a fixed multiplier over nominal channel latency.

## `sources/bpf-next/drivers/acpi/acpi_platform.c`
- Purpose: generic ACPI-to-platform-device enumerator.
- Important symbols: `forbidden_id_list`, `acpi_create_platform_device()`, `acpi_platform_fill_resource()`, remove notifier `acpi_platform_device_remove_notify()`, and `acpi_platform_init()`.
- Dependencies/integration: consumes ACPI resources and properties, chooses an appropriate parent device, assigns ACPI fwnodes, and registers `platform_device`s. Also listens for ACPI reconfiguration remove events to unregister matching platform devices.
- Risks/study notes: device creation is intentionally conservative: some IDs are forbidden entirely, and one class is only allowed when `_CRS` is absent. Resource parenting to a PCI parent is an important detail for window/resource accounting.

## `sources/bpf-next/drivers/acpi/acpi_pnp.c`
- Purpose: large ACPI PNP-ID matcher used to classify certain ACPI nodes as PNP devices.
- Important symbols: giant `acpi_pnp_device_ids[]`, wildcard-aware `matching_id()`, `acpi_pnp_match()`, trivial attach callback, `acpi_is_pnp_device()`, and `acpi_pnp_init()`.
- Dependencies/integration: plugs into ACPI scan handling; other code can test `adev->handler == &acpi_pnp_handler` via `acpi_is_pnp_device()`.
- Risks/study notes: the matching logic only wildcards hexadecimal positions 3-6 via `X`, so list formatting matters. The file is mostly data; the main research value is understanding that ACPI PNP classification is table-driven here.

## `sources/bpf-next/drivers/acpi/acpi_processor.c`
- Purpose: ACPI processor enumeration, per-CPU bookkeeping, errata detection, hotplug attach/eject, early processor-control negotiation, and `_CST` idle-state parsing.
- Important symbols: per-CPU `processors`, global `errata`, `acpi_processor_get_info()`, `acpi_processor_add()`, duplicate-ID tracking helpers, `acpi_processor_init()`, early `_OSC`/`_PDC` support, and exported `acpi_processor_evaluate_cst()`.
- Dependencies/integration: central bridge between ACPI processor objects/devices and CPU core infrastructure (`acpi_map_cpu`, `arch_register_cpu`, `get_cpu_device`, `acpi_bind_one`). Also creates pseudo platform devices for `acpi-cpufreq` and `pcc-cpufreq`.
- Risks/study notes: this file mixes enumeration, policy hints, firmware quirks, and idle-state parsing. The Processor-vs-Device distinction (`Processor()` object vs `_UID`-based device) is fundamental. `_CST` parsing is defensive, but still assumes ACPICA object structure correctness once element types pass.

## `sources/bpf-next/drivers/acpi/acpi_tad.c`
- Purpose: ACPI Time and Alarm Device driver exposing wake timers, status, capabilities, optional real-time control, and optional RTC-class integration.
- Important symbols: capability bits `ACPI_TAD_*`, packed `struct acpi_tad_rt`, `_GCP/_GRT/_SRT/_STV/_TIV/_STP/_TIP/_CWS/_GWS` method wrappers, sysfs attrs for AC/DC alarms and policies, capability-driven visibility logic, and RTC ops.
- Dependencies/integration: matches `ACPI000E`, relies on runtime PM and the ACPI PM domain, can register an RTC device, and exposes most functionality through sysfs on the platform device.
- Risks/study notes: the probe path is capability-sensitive and firmware-facing. One visible bug-risk is `if (ACPI_TAD_AC_WAKE)` in `acpi_tad_probe()`, which tests a constant bit value rather than `caps`. The real-time sysfs input format is rigid colon-separated fields, and AML method return-value conventions are used heavily.
