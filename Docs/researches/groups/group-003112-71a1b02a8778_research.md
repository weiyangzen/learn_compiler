## `sources/bpf-next/drivers/powercap/intel_rapl_common.c`
Purpose: shared Intel/AMD RAPL core that discovers per-package/per-domain power/energy controls, exposes them through `powercap`, optionally bridges energy counters into perf PMU, and preserves power-limit state across suspend. Important symbols: `rapl_package`, `rapl_domain`, `rapl_init_domains()`, `rapl_read_data_raw()`, `rapl_write_data_raw()`, `rapl_unit_xlate()`, `rapl_detect_domains()`, `rapl_package_register_powercap()`, PMU paths under `CONFIG_PERF_EVENTS`, and exported helpers such as `rapl_add_package*()`, `rapl_remove_package*()`, `rapl_package_add_pmu*()`.

Dependencies/integration: consumes interface-specific callbacks and tables from `struct rapl_if_priv` (`read_raw`, `write_raw`, `defaults`, primitive metadata), registers `powercap_zone_ops`/constraint ops with `powercap_sys`, uses CPU hotplug locking (`cpus_read_lock`), topology helpers, MSR feature checks, and suspend notifier hooks. Risks/study notes: many flows rely on correct primitive tables and per-domain register maps; PL/constraint index translation is sparse and can silently hide unsupported limits; TPMI/MSR/PSYS fixups alter primitive IDs; package removal frees memory from the package zone release path, so lifetime depends on unregister ordering; PMU uses a synthetic fixed scale (`2^-32 J`) and timer-based draining to avoid hardware counter wrap.

## `sources/bpf-next/drivers/powercap/intel_rapl_msr.c`
Purpose: MSR-backed RAPL transport driver that binds CPU families to default behaviors, supplies register layouts/primitive masks, and hooks package add/remove to CPU hotplug. Important symbols: `rapl_msr_priv_intel`, `rapl_msr_priv_amd`, `rpi_msr[]`, family-specific `rapl_defaults_*`, `rapl_cpu_online()`, `rapl_cpu_down_prep()`, `rapl_msr_read_raw()`, `rapl_msr_write_raw()`, and `rapl_msr_probe()`.

Dependencies/integration: depends on `intel_rapl_common.c` exports, x86 CPU ID matching, MSR helpers (`rdmsrq_safe_on_cpu`, `wrmsrq_safe`), IOSF MBI for Atom floor-frequency control, `powercap_register_control_type()`, and dynamic CPUHP state registration. Risks/study notes: platform behavior is table-driven, so a wrong `rapl_defaults_*` mapping changes unit decoding, PL4 exposure, or PMU support; PMU direct reads bypass IPI and assume package-scoped readability; Intel and AMD share the same control type name but have sharply different register coverage.

## `sources/bpf-next/drivers/powercap/intel_rapl_tpmi.c`
Purpose: TPMI-backed RAPL transport that parses MMIO-described domains, maps them into the common RAPL core, and creates package instances independent of CPU hotplug. Important symbols: `tpmi_rapl_package`, `rpi_tpmi[]`, `parse_one_domain()`, `rapl_check_unit_tpmi()`, `intel_rapl_tpmi_probe()`, and `tpmi_control_type`.

Dependencies/integration: depends on Intel TPMI auxiliary devices/resources, `readq`/`writeq` MMIO access, `powercap_register_control_type()`, and the common RAPL exported add/remove/PMU helpers. Risks/study notes: parser is strict about version, mandatory registers, domain size, and duplicate domain types; only package/system(memory)/DRAM domains are recognized; system/PSYS is only accepted for domain roots via `TPMI_RAPL_DOMAIN_INFO`; TPMI reuses common floor-frequency logic even though clamp bits may be unsupported, so failures are intentionally ignored.

## `sources/bpf-next/drivers/powercap/powercap_sys.c`
Purpose: generic `powercap` sysfs/class layer that registers control types and zones, synthesizes constraint attributes, and routes sysfs reads/writes into driver callbacks. Important symbols: `powercap_register_control_type()`, `powercap_register_zone()`, `powercap_unregister_*()`, seeded `constraint_attrs[]`, `create_power_zone_common_attributes()`, and the `powercap_class`.

Dependencies/integration: consumers provide `struct powercap_control_type_ops`, `powercap_zone_ops`, and `powercap_zone_constraint_ops`; this layer manages IDs with `idr`, allocates device attribute arrays dynamically, and exposes standard attributes like `enabled`, `energy_uj`, `constraint_N_power_limit_uw`. Risks/study notes: attribute generation is global and pre-seeded once at init; zone registration requires either energy or power getters plus valid control type membership; lifetime is subtle because `device_unregister()` drives final cleanup and may call driver `release` hooks that free enclosing objects.

## `sources/bpf-next/drivers/pps/Kconfig`
Purpose: top-level PPS feature gating. Important configuration: `PPS` builds `pps_core`, `PPS_DEBUG` adds debug logging, `NTP_PPS` enables in-kernel time consumer support but is blocked by `NO_HZ_COMMON`, and it includes client/generator submenus. Integration/risk/study notes: this file controls whether `kc.c` is compiled into the core and whether client/generator trees even appear; the tickless restriction is explicit and important for understanding why hardpps support is optional.

## `sources/bpf-next/drivers/pps/Makefile`
Purpose: builds the PPS core and subdirectories. Important configuration: `pps_core-y := pps.o kapi.o sysfs.o`, optional `kc.o` under `CONFIG_NTP_PPS`, `obj-y += clients/`, and generators only when `CONFIG_PPS_GENERATOR` is enabled. Integration/risk/study notes: `ccflags-$(CONFIG_PPS_DEBUG) := -DDEBUG` affects all PPS compilation units, so many `dev_dbg/pr_debug` paths become materially more useful during trace/debug work.

## `sources/bpf-next/drivers/pps/clients/Kconfig`
Purpose: client-driver menu for PPS signal sources. Important configuration: `PPS_CLIENT_KTIMER`, `PPS_CLIENT_LDISC` (`depends on TTY`), `PPS_CLIENT_PARPORT` (`depends on PARPORT`), and `PPS_CLIENT_GPIO`. Integration/risk/study notes: each option maps directly to a small standalone driver; dependency lines tell you which kernel subsystems must be present before studying behavior in code.

## `sources/bpf-next/drivers/pps/clients/Makefile`
Purpose: maps PPS client configs to objects. Important configuration: each client builds into its own module/object, and debug builds inherit `-DDEBUG`. Integration/risk/study notes: there is no shared client support object here; all common PPS behavior lives in `kapi.c`/`pps.c`.

## `sources/bpf-next/drivers/pps/clients/pps-gpio.c`
Purpose: PPS source driver using a GPIO interrupt, with optional echo output pulse. Important symbols: `struct pps_gpio_device_data`, `pps_gpio_irq_handler()`, `pps_gpio_echo()`, `pps_gpio_setup()`, `get_irqf_trigger_flags()`, and `pps_gpio_probe()/remove()`.

Dependencies/integration: relies on gpiod consumer APIs, firmware/device properties (`assert-falling-edge`, `echo-active-ms`), platform devices, timers for echo deassert, and PPS core registration via `pps_register_source()`/`pps_event()`. Risks/study notes: `capture_clear` exists in state but is never populated from firmware in the visible code, so clear-edge support looks dormant unless set elsewhere; IRQ edge interpretation depends on reading GPIO level at interrupt time, which can be sensitive to signal width/bounce; remove unconditionally sets echo pin low.

## `sources/bpf-next/drivers/pps/clients/pps-ktimer.c`
Purpose: synthetic PPS source for testing that emits one assert event per second from a kernel timer. Important symbols: global `pps`, `ktimer`, `pps_ktimer_event()`, and static `pps_ktimer_info`. Dependencies/integration: trivial user of PPS core registration and `pps_event()`. Risks/study notes: it is explicitly a debug/test source, not precise timing hardware; only assert edges are generated.

## `sources/bpf-next/drivers/pps/clients/pps-ldisc.c`
Purpose: serial line-discipline PPS source using carrier-detect transitions on a TTY. Important symbols: `pps_tty_dcd_change()`, `pps_tty_open()/close()`, `pps_ldisc_ops`, and `pps_lookup_dev()` cookie binding. Dependencies/integration: layers on top of `N_TTY`, registers `N_PPS`, and uses the PPS core’s lookup-cookie escape hatch to map `tty_struct *` back to a `pps_device`. Risks/study notes: comments call out convoluted ldisc locking; lookup returning `NULL` is treated as unexpected but survivable; this is a good file to study the intended use of `pps_lookup_dev()`.

## `sources/bpf-next/drivers/pps/clients/pps_parport.c`
Purpose: PPS source over a parallel-port ACK interrupt, optionally polling for clear-edge timing. Important symbols: module param `clear_wait`, `struct pps_client_pp`, `parport_irq()`, `parport_attach()/detach()`, and the `pps_client_index` IDA. Dependencies/integration: depends on parport registration/claiming, PPS core source registration, and uses local interrupt disabling during clear-edge polling to reduce jitter. Risks/study notes: the clear-edge capture path is intentionally fragile and self-disables after repeated timeouts; detach assumes `port->cad` naming to identify ownership, which the code itself labels ugly.

## `sources/bpf-next/drivers/pps/generators/Kconfig`
Purpose: config menu for PPS signal generators rather than PPS consumers. Important configuration: `PPS_GENERATOR`, `PPS_GENERATOR_DUMMY`, and Intel-specific `PPS_GENERATOR_TIO` gated on `X86 && CPU_SUP_INTEL`. Integration/risk/study notes: this is a separate subsystem from regular PPS sources, reflected in different core files and device class naming.

## `sources/bpf-next/drivers/pps/generators/Makefile`
Purpose: builds PPS generator core plus optional generator drivers. Important configuration: `pps_gen_core-y := pps_gen.o sysfs.o`, optional `pps_gen-dummy.o` and `pps_gen_tio.o`, plus shared debug define. Integration/risk/study notes: generators have their own core and sysfs, parallel to but separate from `pps.o`/`sysfs.o`.

## `sources/bpf-next/drivers/pps/generators/pps_gen-dummy.c`
Purpose: debug generator that never emits a real pulse but reports random-delay “missed pulse” events. Important symbols: `get_random_delay()`, `pps_gen_ktimer_event()`, `pps_gen_dummy_get_time()`, `pps_gen_dummy_enable()`, and `pps_gen_dummy_info`. Dependencies/integration: uses generator core registration and emits `PPS_GEN_EVENT_MISSEDPULSE` through `pps_gen_event()`. Risks/study notes: this is intentionally synthetic; enable/disable is timer-based and uses system real time.

## `sources/bpf-next/drivers/pps/generators/pps_gen.c`
Purpose: PPS generator core providing char-device userspace API, event delivery, device/class management, and registration helpers for generator drivers. Important symbols: `struct pps_gen_device`, `pps_gen_register_source()`, `pps_gen_unregister_source()`, `pps_gen_event()`, ioctl handlers (`PPS_GEN_SETENABLE`, `PPS_GEN_USESYSTEMCLOCK`, `PPS_GEN_FETCHEVENT`), and `pps_gen_register_cdev()`.

Dependencies/integration: generator drivers fill `struct pps_gen_source_info`; this file manages `/dev/pps-genN`, sysfs groups from `pps_gen_groups`, wait queues, fasync, and IDA allocation. Risks/study notes: `pps_gen_cdev_poll()` always returns readable after wait setup instead of checking event freshness, unlike PPS core polling; destruction path splits cleanup between `device_destroy()` and release callback, so lifetime is device-reference driven.

## `sources/bpf-next/drivers/pps/generators/pps_gen_tio.c`
Purpose: Intel Time-Aware IO PPS generator using ART-related hardware compare registers and an hrtimer to schedule upcoming edges safely ahead of time. Important symbols: `struct pps_tio`, register helpers for `TIOCTL/TIOCOMPV/TIOEC`, `pps_generate_next_pulse()`, `hrtimer_callback()`, `pps_tio_gen_enable()`, and ACPI-matched platform probe/remove.

Dependencies/integration: depends on ART/TSC feature presence, `ktime_real_to_base_clock(CSID_X86_ART, ...)`, MMIO resources, the generator core, and CLOCK_REALTIME hrtimers. Risks/study notes: missed hardware events disable the generator and raise `PPS_GEN_EVENT_MISSEDPULSE`; enable logic assumes ART-based time translation is available; compare values are programmed half a second apart with an early safety margin and a small hardware delay compensation constant.

## `sources/bpf-next/drivers/pps/generators/sysfs.c`
Purpose: sysfs surface for PPS generators. Important symbols: `system_show`, `time_show`, `enable_store`, and exported `pps_gen_groups[]`. Dependencies/integration: calls back into generator driver methods via `pps_gen->info->get_time` and `enable`; attached by the generator core’s class. Risks/study notes: sysfs writes and ioctl `SETENABLE` both mutate `pps_gen->enabled`, so study both paths together when reasoning about state transitions.

## `sources/bpf-next/drivers/pps/kapi.c`
Purpose: exported kernel-facing PPS API for source drivers. Important symbols: `pps_register_source()`, `pps_unregister_source()`, `pps_event()`, `pps_add_offset()`, and default echo helper `pps_echo_client_default()`. Dependencies/integration: allocates `pps_device`, delegates char-device creation to `pps_register_cdev()`, pushes events to optional kernel consumer via `pps_kc_event()`, and wakes waiters/fasync listeners. Risks/study notes: `pps_event()` runs in IRQ context and executes echo callbacks under the device spinlock; default parameter validation is strict about time-format bits and supported capability masks.

## `sources/bpf-next/drivers/pps/kc.c`
Purpose: optional in-kernel PPS consumer binding layer for `hardpps()`. Important symbols: `pps_kc_bind()`, `pps_kc_remove()`, `pps_kc_event()`, and global binding state guarded by `pps_kc_hardpps_lock`. Dependencies/integration: compiled only with `CONFIG_NTP_PPS`, called from PPS core ioctl handling and event delivery. Risks/study notes: supports only one bound source globally; bind/unbind semantics are edge-mask driven and intentionally reject competing sources.

## `sources/bpf-next/drivers/pps/kc.h`
Purpose: header exposing kernel-consumer helpers or stubs. Important symbols: real declarations under `CONFIG_NTP_PPS`, inline `-EOPNOTSUPP`/no-op stubs otherwise. Integration/risk/study notes: this keeps caller code simple and makes `NTP_PPS` a build-time feature switch rather than a runtime branch everywhere.

## `sources/bpf-next/drivers/pps/pps.c`
Purpose: main LinuxPPS core implementing char device API, device registration, fetch/wait semantics, compat ioctl handling, and lookup by cookie. Important symbols: `pps_register_cdev()`, `pps_unregister_cdev()`, `pps_cdev_ioctl()`, `pps_cdev_pps_fetch()`, `pps_lookup_dev()`, `pps_idr`, and `pps_class`.

Dependencies/integration: works with `kapi.c` allocation/event paths, optional kernel-consumer binding from `kc.c`, sysfs groups from `pps_groups`, and RFC 2783-style ioctls. Risks/study notes: `PPS_SETPARAMS` sanitizes writable fields to avoid leaking caller stack bytes later; `pps_lookup_dev()` returns an object without taking a new ref and is only safe until unregister; poll checks `last_fetched_ev` vs `last_ev`, unlike generator core.

## `sources/bpf-next/drivers/pps/sysfs.c`
Purpose: sysfs view for PPS sources. Important symbols: read-only attributes `assert`, `clear`, `mode`, `echo`, `name`, `path`, and exported `pps_groups[]`. Dependencies/integration: attached by the PPS core class to each `pps_device`. Risks/study notes: this file uses `sprintf()` rather than `sysfs_emit()`, and it reads device state without explicit locking, so values are observational rather than strongly serialized.

## `sources/bpf-next/drivers/ps3/Makefile`
Purpose: build map for PS3-specific drivers. Important configuration: `ps3-vuart`, `ps3av_mod`, system manager, storage lib, and logical performance monitor are all independently gated by config options. Integration/risk/study notes: the files in this work item are a small interconnected subset; `ps3-sys-manager` depends on `ps3-vuart`, while `ps3-lpm` is separate.

## `sources/bpf-next/drivers/ps3/ps3-lpm.c`
Purpose: PS3 Logical Performance Monitor driver exposing hypervisor-backed PMU control, counters, signal routing, bookmarks, and trace-buffer access through exported helper APIs. Important symbols: `struct ps3_lpm_priv`, static singleton `lpm_priv`, `ps3_lpm_open()/close()`, counter read/write helpers, `ps3_enable_pm()/disable_pm()`, `ps3_lpm_copy_tb*()`, and many `ps3_set_*` exported control functions.

Dependencies/integration: tightly coupled to PS3 LV1 hypercalls (`lv1_*`), Cell PMU definitions, PS3 system bus enumeration, and global exported APIs used elsewhere in PS3 performance tooling. Risks/study notes: singleton design means only one instance/device is supported; many exported entry points assume `lpm_priv` exists and will `BUG()` or dereference it; write-only hardware registers are mirrored in software shadow state; trace-buffer cache alignment rules are strict and enforced in `ps3_lpm_open()`.

## `sources/bpf-next/drivers/ps3/ps3-sys-manager.c`
Purpose: PS3 system-manager protocol driver over VUART port 2, handling power/reset/thermal notifications and final shutdown/restart handshakes with the hypervisor-side policy manager. Important symbols: protocol enums and packed payload helpers, `ps3_sys_manager_send_attr()`, `ps3_sys_manager_send_next_op()`, `ps3_sys_manager_handle_msg()/handle_event()/handle_cmd()`, and final restart/poweroff routines.

Dependencies/integration: built atop `ps3-vuart` async reads/writes, registers platform restart/poweroff ops via `ps3_sys_manager_register_ops()`, and uses `kill_cad_pid(SIGINT, 1)` to surface button presses into generic Linux shutdown flow. Risks/study notes: protocol parsing assumes only 24- or 32-byte messages; several paths `BUG_ON` read failures instead of recovering; final poweroff/restart loops never return and rely on synchronous polling after async reads are canceled.

## `sources/bpf-next/drivers/ps3/ps3-vuart.c`
Purpose: PS3 virtual UART transport layer implementing interrupt-driven queued TX/RX, optional async-read work scheduling, trigger/mask programming, and registration glue for higher-level VUART port drivers like system-manager. Important symbols: `struct ps3_vuart_port_priv`, `struct list_buffer`, `ps3_vuart_write()/read()`, `ps3_vuart_read_async()`, interrupt-stage handlers, global `vuart_bus_priv`, and `ps3_vuart_port_driver_register()`.

Dependencies/integration: depends on PS3 LV1 virtual-UART hypercalls, PS3 system bus devices/drivers, workqueues, and a shared interrupt bitmap covering the small fixed port set. Risks/study notes: queueing is copy-based and can grow with pending traffic; some error paths use `BUG_ON`; async-read semantics are “single outstanding trigger” only; shutdown intentionally leaves polled reads usable so `ps3-sys-manager` can finish the poweroff protocol after interrupts are disabled.
