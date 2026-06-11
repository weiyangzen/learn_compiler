## `sources/bpf-next/drivers/watchdog/watchdog_dev.c`
- Purpose: generic watchdog core character-device layer for `/dev/watchdog` and `/dev/watchdogN`; owns open/close/ioctl/write semantics, sysfs exposure, worker-driven keepalive scheduling, suspend/resume hooks, and legacy minor handling.
- Important symbols/config: `watchdog_core_data` lifecycle via `watchdog_cdev_register()/unregister()`, timing helpers (`watchdog_need_worker()`, `watchdog_next_keepalive()`, `__watchdog_ping()`), file ops (`watchdog_open()/release()/ioctl()/write()`), module params `handle_boot_enabled` and `open_timeout`, sysfs attrs under `CONFIG_WATCHDOG_SYSFS`, pretimeout calls via `watchdog_hrtimer_pretimeout_*()`.
- Dependencies/integration: depends on `watchdog_core.h` types/bit flags, per-driver `watchdog_device` ops, `watchdog_pretimeout.*`, `hrtimer`, `kthread_worker`, miscdevice for legacy `/dev/watchdog`, tracepoints in `trace/events/watchdog.h`. Drivers register through `watchdog_dev_register()`, then this file mediates userspace ABI and fallback kernel keepalive.
- Risks: mixed state between `WDOG_ACTIVE`, `WDOG_HW_RUNNING`, `_WDOG_DEV_OPEN`, and magic-close bits is subtle; incorrect driver ops can break module refcounting or worker scheduling; `watchdog_hrtimer_pretimeout_start()` is invoked from several paths so timeout/pretimeout invariants matter; open-deadline behavior changes when hardware is already running.
- Study notes: follow the lock discipline comment blocks closely; read `watchdog_start/stop/ping` together with `watchdog_update_worker`; legacy id `0` gets both miscdevice and cdev paths; suspend/resume deliberately pings once and then cancels queued work.

## `sources/bpf-next/drivers/watchdog/watchdog_hrtimer_pretimeout.c`
- Purpose: software hrtimer-based pretimeout notification path for watchdogs lacking hardware pretimeout signaling.
- Important symbols/config: `watchdog_hrtimer_pretimeout()`, `watchdog_hrtimer_pretimeout_init()/start()/stop()`. `start()` arms a relative timer for `timeout - pretimeout` seconds.
- Dependencies/integration: uses `watchdog_core_data.pretimeout_timer`, `watchdog_notify_pretimeout()` from governor code, and `watchdog_pretimeout_invalid()` validation from the header/API layer.
- Risks: `watchdog_hrtimer_pretimeout_start()` currently starts the timer when `WDIOF_PRETIMEOUT` is *not* set and the pretimeout value is valid; that inversion is notable and worth checking against intended semantics. Software timer precision and cancellation ordering matter around restart/stop paths.
- Study notes: read this alongside `watchdog_dev.c` start/ping/stop sites and governor registration to understand when pretimeout delivery is hardware-backed versus framework-backed.

## `sources/bpf-next/drivers/watchdog/watchdog_pretimeout.c`
- Purpose: manages pretimeout governors and the set of watchdog devices that can emit pretimeout events.
- Important symbols/config: global `default_gov`, `pretimeout_lock` for device/governor pointer changes, `governor_lock` for governor list serialization, `watchdog_register_governor()/unregister_governor()`, `watchdog_register_pretimeout()/unregister_pretimeout()`, sysfs helpers for governor enumeration/get/set.
- Dependencies/integration: tied to `watchdog_pretimeout.h` ABI and `watchdog_device->gov`; sysfs-facing functions are called from `watchdog_dev.c`; governor callbacks run inside `watchdog_notify_pretimeout()`.
- Risks: governor callback executes while `pretimeout_lock` is held, so governor implementations must be careful about sleeping or reentry; default-governor replacement updates all registered devices under spinlock; list/object lifetime relies on strict unregister ordering.
- Study notes: the split locking model is deliberate: mutex for external registration/user operations, spinlock for fast-path pointer/state updates. Default governor matching is string-based against `WATCHDOG_PRETIMEOUT_DEFAULT_GOV`.

## `sources/bpf-next/drivers/watchdog/watchdog_pretimeout.h`
- Purpose: public internal header for pretimeout governor support, including compile-time stubs when the feature is disabled.
- Important symbols/config: `struct watchdog_governor`, `WATCHDOG_GOV_NAME_MAXLEN`, conditional APIs under `CONFIG_WATCHDOG_PRETIMEOUT_GOV`, and compile-time default governor name selection via `CONFIG_WATCHDOG_PRETIMEOUT_DEFAULT_GOV_*`.
- Dependencies/integration: included by both core device code and governor implementation code; controls whether sysfs governor attributes in `watchdog_dev.c` are meaningful.
- Risks: when governor support is off, helper stubs return `-EINVAL` or no-op, so callers must tolerate that; default governor macro is only defined for configured variants shown here.
- Study notes: this header is the switchboard for feature presence; read it before following pretimeout code paths.

## `sources/bpf-next/drivers/watchdog/wd501p.h`
- Purpose: register-offset and status-bit definitions for ICS WDT500/501 ISA/PCI drivers.
- Important symbols/config: register macros based on global `io`, including PCI-only registers (`WDT_CLOCK`, `WDT_OPTONOTRST`, `WDT_OPTORST`, `WDT_PROGOUT`), and status bits such as `WDC_SR_TGOOD`, `WDC_SR_FANGOOD`, `WDC_SR_PSUOVER`.
- Dependencies/integration: consumed by both `wdt.c` and `wdt_pci.c`; assumes the including C file defines `io`.
- Risks: macros depend on a raw `io` symbol, so inclusion outside the intended drivers would be fragile; comments show model-specific bit validity and active-low semantics that the callers must interpret correctly.
- Study notes: use this as the hardware map when reading the ISA/PCI ICS watchdog drivers; PCI and ISA share many registers but not all.

## `sources/bpf-next/drivers/watchdog/wdat_wdt.c`
- Purpose: ACPI WDAT watchdog driver that interprets firmware-described instruction sequences instead of hardcoding register operations.
- Important symbols/config: `struct wdat_instruction`, `struct wdat_wdt`, `wdat_wdt_run_action()` dispatcher for `ACPI_WDAT_*` actions, module params `nowayout` and `timeout`, suspend/resume handlers that account for firmware stopping behavior.
- Dependencies/integration: depends on ACPI WDAT table parsing (`acpi_get_table()`), platform resources mapped from the companion platform device, and watchdog core registration via `devm_watchdog_register_device()`.
- Risks: correctness depends on firmware table quality; unsupported address spaces/actions are skipped or rejected; `wdat_wdt_ops` is mutated at probe time to add `get_timeleft`, which is fine but non-const behavior worth noting; countdown unit conversion relies on `timer_period`.
- Study notes: read probe in three phases: table validation, resource matching/mapping, instruction bucketing. `SET_REBOOT`, boot status clearing, and running-state discovery are firmware-driven capabilities, not guaranteed.

## `sources/bpf-next/drivers/watchdog/wdrtas.c`
- Purpose: PowerPC RTAS-based watchdog using firmware services plus an optional misc temperature device.
- Important symbols/config: raw RTAS tokens (`wdrtas_token_*`), `wdrtas_set_interval()/get_interval()`, `wdrtas_timer_keepalive()` via repeated `event-scan`, miscdevices `watchdog` and `temperature`, reboot notifier, `wdrtas_nowayout`.
- Dependencies/integration: does not use the generic watchdog core registration model; instead exposes legacy miscdevice ABI directly and talks to firmware with `rtas_call()`/`rtas_get_sensor()`.
- Risks: `wdrtas_get_status()` and `wdrtas_get_boot_status()` are TODO stubs returning `0`; interval is rounded to minutes; keepalive path dumps firmware events synchronously; temperature read copies only one byte of an `int`, matching legacy behavior but truncating values.
- Study notes: token discovery in `wdrtas_get_tokens()` determines feature availability; watch the fallback path when `ibm,get-system-parameter` is absent.

## `sources/bpf-next/drivers/watchdog/wdt.c`
- Purpose: legacy ISA driver for ICS WDT500/501 cards with optional temperature/fan monitoring and interrupt-based fault reporting.
- Important symbols/config: module params `heartbeat`, `nowayout`, `io`, `irq`, `tachometer`, `type`; hardware helpers `wdt_ctr_mode/load`, watchdog ops `wdt_start/stop/ping`, status decoding via `wdt_get_status()`.
- Dependencies/integration: uses `wd501p.h` register map, direct port I/O, IRQ handler, reboot notifier, and miscdevices for watchdog and temperature.
- Risks: bypasses generic watchdog core; single-open via global bit only; `wdt_release()` leaves the open bit set on unexpected close, effectively locking the device while watchdog keeps running; hardware probing is manual and parameter-driven.
- Study notes: `type` gates which status bits are meaningful; interrupt path is mostly logging and optional software reboot, not normal keepalive handling.

## `sources/bpf-next/drivers/watchdog/wdt285.c`
- Purpose: Footbridge/Intel 21285 watchdog driver using timer 4 hardware and Xen-era legacy miscdevice ABI.
- Important symbols/config: `soft_margin`, `reload`, `watchdog_ping()`, `watchdog_open()` enabling timer registers, `ONLY_TESTING` conditional IRQ mode versus irreversible watchdog enable.
- Dependencies/integration: direct register access through architecture headers (`dec21285.h`, `mach/hardware.h`), miscdevice registration, no generic watchdog core.
- Risks: no stop path in real mode once the SA110 control bit is set; no magic-close/nowayout support; `stream_open()` return value is ignored in `watchdog_open()`.
- Study notes: very small driver; the main logic is timeout-to-reload conversion `soft_margin * (mem_fclk_21285 / 256)`.

## `sources/bpf-next/drivers/watchdog/wdt977.c`
- Purpose: Super I/O watchdog driver for Winbond W83977AF, historically Netwinder-oriented but not limited to it.
- Important symbols/config: `timeout`/`timeoutM`, `testmode`, `nowayout`, Super I/O unlock/register protocol in `wdt977_start()/stop()/keepalive()`, `wdt977_get_status()` reading register `F4`.
- Dependencies/integration: direct port I/O to `0x370/0x371`, reboot notifier, miscdevice watchdog ABI, optional Netwinder-specific timeout doubling in `wdt977_set_timeout()`.
- Risks: unit conversion to minutes is hardware-quirk-sensitive; `wd977_exit()` unconditionally releases I/O region even on Netwinder where init did not request it; status/bootstatus coverage is minimal.
- Study notes: study the Aux2/Aux1 device selection flow; timeout range is effectively 60..15300 seconds because of minute granularity.

## `sources/bpf-next/drivers/watchdog/wdt_pci.c`
- Purpose: PCI variant of the ICS WDT500/501 driver, structurally parallel to `wdt.c` but with PCI setup and slightly different programming sequence.
- Important symbols/config: global single-device policy via `dev_count`, module params matching ISA driver, PCI probe/remove, start/stop/ping helpers with `udelay(8)` spacing, shared IRQ handler `wdtpci_interrupt()`.
- Dependencies/integration: PCI resource BAR 2, `wd501p.h` in PCI mode, reboot notifier, miscdevices for watchdog and temperature.
- Risks: only one card supported globally because of `/dev/watchdog`; like the ISA driver, it bypasses the generic watchdog core; direct global state (`io`, `irq`, `expect_close`) makes multi-device extension nontrivial.
- Study notes: compare with `wdt.c` to see what changed for PCI hardware, especially the clock source and `CTR2` programming differences.

## `sources/bpf-next/drivers/watchdog/wm831x_wdt.c`
- Purpose: watchdog driver for WM831x PMICs using the watchdog core and secure register unlock/lock sequences.
- Important symbols/config: `struct wm831x_wdt_drvdata`, discrete timeout table `wm831x_wdt_cfgs[]`, start/stop/ping/set_timeout ops, platform-data-based action configuration in probe.
- Dependencies/integration: depends on WM831x MFD core APIs (`wm831x_reg_*`, `wm831x_set_bits`), watchdog core helpers (`watchdog_set_nowayout`, `watchdog_set_drvdata`), and parent platform data for policy bits.
- Risks: timeout support is limited to enumerated table entries; ping requires `WM831X_WDOG_RST_SRC` capability; probe rewrites watchdog action fields if platform data is present.
- Study notes: configuration is register-value-driven rather than arithmetic; driver-local mutex protects multi-step unlock/write/lock transactions.

## `sources/bpf-next/drivers/watchdog/wm8350_wdt.c`
- Purpose: watchdog core driver for WM8350 PMICs with very small timeout set and shared static device instance.
- Important symbols/config: `wm8350_wdt_cfgs[]` supports only 1/2/4 seconds, global `wm8350_wdt` object, global `wdt_mutex`, start/stop/ping/set_timeout ops on `WM8350_SYSTEM_CONTROL_2`.
- Dependencies/integration: uses WM8350 core register APIs, platform device parent data, and `devm_watchdog_register_device()`.
- Risks: static global watchdog device means the driver assumes one active instance; timeout range is tiny; ping rewrites the same register value rather than dedicated kick semantics.
- Study notes: much simpler than WM831x; focus on register masking (`WM8350_WDOG_TO_MASK`, `WM8350_WDOG_MODE_MASK`) and shared-object implications.

## `sources/bpf-next/drivers/watchdog/xen_wdt.c`
- Purpose: Xen hypervisor-backed watchdog driver that exposes a watchdog device by wrapping `SCHEDOP_watchdog`.
- Important symbols/config: global `struct sched_watchdog wdt`, module params `timeout` and `nowayout`, ops `xen_wdt_start/stop/kick/get_timeleft`, platform self-registration in module init.
- Dependencies/integration: depends on Xen guest detection, hypercalls, and watchdog core registration; probe validates hypervisor support by issuing a test watchdog op.
- Risks: global `wdt.id` is the sole active-instance state; `xen_wdt_start()` treats positive hypercall return as newly assigned watchdog id and `BUG_ON(!err)` on zero/negative unexpected cases; suspend/resume preserves id manually.
- Study notes: unlike hardware drivers, time-left is based on local `wdt_expires`, not a hypervisor query.

## `sources/bpf-next/drivers/watchdog/xilinx_wwdt.c`
- Purpose: watchdog core driver for Xilinx Versal window watchdog, including calculation of closed/open windows from timeout and clock.
- Important symbols/config: `struct xwwdt_device`, module params `wwdt_timeout` and `closed_window_percent`, register layout constants, `xilinx_wwdt_start()` programming `FWR`/`SWR`, and ping via `WSW`.
- Dependencies/integration: platform MMIO resource, enabled clock, watchdog core support for `min_hw_heartbeat_ms`/`max_hw_heartbeat_ms`.
- Risks: no stop op, and `watchdog_set_nowayout(..., 1)` hardwires nowayout; timeout/window math has special handling when requested timeout exceeds hardware combined window width; misconfigured closed-window percentage is silently clamped to supported bounds with info logs.
- Study notes: this driver is interesting because the watchdog core worker can extend effective timeout when `max_hw_heartbeat_ms` is smaller than requested userspace timeout.

## `sources/bpf-next/drivers/watchdog/ziirave_wdt.c`
- Purpose: I2C watchdog driver for Zodiac RAVE hardware plus sysfs-driven firmware update/inspection support.
- Important symbols/config: watchdog register commands (`ZIIRAVE_WDT_*`), firmware-update protocol (`ZIIRAVE_CMD_*`), `struct ziirave_wdt_data`, sysfs attrs `firmware_version`, `bootloader_version`, `reset_reason`, `update_firmware`, module params `wdt_timeout`, `reset_duration`, `nowayout`.
- Dependencies/integration: I2C SMBus byte/block ops, ihex firmware loader/parsing, watchdog core registration, OF property `reset-duration-ms`.
- Risks: firmware update is synchronous and stateful, with sleeps and bootloader jumps; readonly address filtering and page-boundary split logic are critical for correctness; reset reason is validated against a sparse string table and invalid values fail probe.
- Study notes: this is both a watchdog driver and a field-update transport. Read `ziirave_firm_upload()` and `ziirave_firm_verify()` together; sysfs update path re-reads firmware revision and reapplies timeout after flashing.

## `sources/bpf-next/drivers/xen/Kconfig`
- Purpose: build-time feature matrix for Xen drivers and subsystems under `drivers/xen/`.
- Important symbols/config: enables ballooning, xenfs, grant devices, PCI backends, ACPI/EFI helpers, virtio-on-Xen, memory hotplug limits, scrub-pages default, and many backend/frontend modules. Relevant to visible sources: `XEN_BALLOON*`, `XEN_ACPI`, `XEN_EFI`, `XEN_DEV_EVTCHN`, `XEN_AUTO_XLATE`, `XEN_PRIVCMD`, `XEN_VIRTIO`.
- Dependencies/integration: Makefile object selection follows these symbols closely; some options `select` helper configs (`SWIOTLB`, `IOMMU_API`, `XEN_PCI_STUB`).
- Risks: many symbols are default-enabled under Xen, so behavior can differ strongly between Dom0, PV, PVHVM, ARM, and x86; help text documents operational assumptions such as memory hotplug workflow.
- Study notes: use this file to map which of the later Xen source files can actually build and in which guest/host roles.

## `sources/bpf-next/drivers/xen/Makefile`
- Purpose: object composition for the Xen driver subtree.
- Important symbols/config: unconditional core objects (`grant-table.o`, `features.o`, `balloon.o`, `manage.o`, `time.o`, `events/`, `xenbus/`), conditional dom0 objects, multi-object module groupings like `xen-gntdev-y`, and feature-specific additions such as `grant-dma-ops.o`.
- Dependencies/integration: directly realizes `drivers/xen/Kconfig` symbols; `events/Makefile` further expands the event-channel implementation.
- Risks: mixed `obj-y`, `obj-m`, and composite-object patterns mean symbol ownership depends on config; `CFLAGS_features.o := -fno-stack-protector` is a special build quirk.
- Study notes: use this as the index of which Xen files are always present versus optional add-ons.

## `sources/bpf-next/drivers/xen/acpi.c`
- Purpose: Xen-specific ACPI glue for sleep-state notification and PCI GSI lookup/export.
- Important symbols/config: `xen_acpi_notify_hypervisor_state()`, wrappers for normal/extended sleep, `xen_acpi_get_gsi_info()`, callback registration via `xen_acpi_register_get_gsi_func()`, and `xen_acpi_get_gsi_from_sbdf()`.
- Dependencies/integration: uses Xen platform hypercalls plus Linux ACPI PCI IRQ lookup/link allocation APIs; exports helper symbols for other Xen code.
- Risks: sleep control values are truncated to 8 or 16 bits depending on mode, with WARN and failure on overflow; GSI lookup uses ACPI-private structures inferred from `acpi_pci_irq_lookup()`.
- Study notes: this file is a bridge layer, not a full driver; its exported helpers are meant for other Xen/Dom0 PCI plumbing.

## `sources/bpf-next/drivers/xen/arm-device.c`
- Purpose: maps and unmaps platform/AMBA MMIO resources into Xen Dom0 guest physical space when devices appear or disappear.
- Important symbols/config: `xen_map_device_mmio()`, `xen_unmap_device_mmio()`, bus notifier callbacks for platform and optional AMBA buses, `arch_initcall()` registration gated by `xen_initial_domain()` and `!acpi_disabled`.
- Dependencies/integration: Xen memory hypercalls `XENMEM_add_to_physmap_range` / `remove_from_physmap`, platform bus and AMBA bus notifier infrastructure, ARM/Xen page size assumptions.
- Risks: partial mapping failure triggers unmap rollback only up to previously processed resources; Dom0-only behavior; PVMMU comments highlight page-granularity assumptions elsewhere in Xen memory handling.
- Study notes: this file is about maintaining the guest-visible MMIO aperture for discovered firmware-described devices.

## `sources/bpf-next/drivers/xen/balloon.c`
- Purpose: full Xen balloon driver handling memory giveback/claim, optional hotplug of additional memory, and export of ballooned pages to other subsystems.
- Important symbols/config: global `balloon_stats`, state machine `BP_*`, worker thread `balloon_thread()`, page list management (`balloon_append()/retrieve()`), Xen reservation helpers `increase_reservation()/decrease_reservation()`, optional hotplug path under `CONFIG_XEN_BALLOON_MEMORY_HOTPLUG`, and exported APIs `balloon_set_new_target()`, `xen_alloc_ballooned_pages()`, `xen_free_ballooned_pages()`.
- Dependencies/integration: deep ties to Xen hypercalls, p2m management, Linux memory hotplug, online-page callbacks, sysctl under `xen/balloon`, and boot-time Xen memory accounting (`xen_extra_mem`, `xen_released_pages`, `xen_unpopulated_pages`).
- Risks: concurrency/state is complex; correct accounting of `current_pages`, `target_pages`, `target_unpopulated`, `total_pages`, and ballooned page counts is essential; hotplug path intentionally drops `balloon_mutex` around `add_memory_resource()` to avoid deadlock; underflow checks lead to warnings or boot failure.
- Study notes: follow three layers separately: page list bookkeeping, hypervisor reservation changes, and hotplug expansion. `balloon_wait_finish()` shows boot-time dependency on initial deflation completing.

## `sources/bpf-next/drivers/xen/biomerge.c`
- Purpose: helper deciding whether two bio segments are physically mergeable under Xen address translation.
- Important symbols/config: `xen_biovec_phys_mergeable()`; when Xen and Linux page sizes match, it compares backend frame numbers (`bfn`) instead of Linux PFNs.
- Dependencies/integration: used by block I/O paths that need Xen-aware contiguity tests.
- Risks: explicitly returns false when Xen and Linux page sizes differ, so merging opportunities are lost in that configuration.
- Study notes: tiny but important ABI detail for paravirtualized block performance.

## `sources/bpf-next/drivers/xen/cpu_hotplug.c`
- Purpose: reacts to Xenstore CPU availability changes and online/offline CPUs accordingly.
- Important symbols/config: `enable_hotplug_cpu()`, `disable_hotplug_cpu()`, `vcpu_online()`, Xenbus watch callback `handle_vcpu_hotplug_event()`, late init registration in `setup_vcpu_hotplug_event()`.
- Dependencies/integration: Xenbus/xenstore notifier infrastructure, architecture hooks `xen_arch_register_cpu()/unregister_cpu()`, CPU hotplug/device-offline APIs.
- Risks: behavior depends on Xenstore string values `"online"`/`"offline"`; non-initial domains log read failures; hotplug operations mix present/online/hotpluggable state carefully but still depend on arch support.
- Study notes: this is a control-plane listener, not scheduler code. The watch is registered once xenstore becomes available.

## `sources/bpf-next/drivers/xen/dbgp.c`
- Purpose: forwards USB debug-port reset lifecycle notifications to the Xen hypervisor.
- Important symbols/config: `xen_dbgp_op()`, exported wrappers `xen_dbgp_reset_prep()` and `xen_dbgp_external_startup()`, PCI versus unknown bus encoding in `physdev_dbgp_op`.
- Dependencies/integration: USB HCD layer, Xen physdev hypercall, optional PCI device identity extraction.
- Risks: only meaningful in initial domain; non-Dom0 returns success without doing anything, which callers must tolerate.
- Study notes: extremely small glue file; mainly used by EHCI debug-port flows.

## `sources/bpf-next/drivers/xen/efi.c`
- Purpose: implements EFI runtime-service shims over Xen platform hypercalls for paravirtualized EFI environments.
- Important symbols/config: many `xen_efi_*` wrappers (`get_time`, variables, capsule APIs, reset), `xen_efi_runtime_setup()`, `efi_mem_desc_lookup()`, and `xen_efi_config_table_is_usable()`.
- Dependencies/integration: Xen platform firmware-info/runtime-call ABI, global `efi` ops table, Xen reboot helpers, EFI runtime version checks.
- Risks: guest-handle setup and structure layout compatibility are critical; some services are unsupported below EFI 2.0; `efi_mem_desc_lookup()` warns but still fills `out_md` after failed hypercall, so callers rely on Xen behaving sanely.
- Study notes: this file is mostly ABI marshalling. `INIT_EFI_OP()` plus `efi_data(op)` is the recurring pattern.

## `sources/bpf-next/drivers/xen/events/Makefile`
- Purpose: builds the Xen event-channel subsystem composite object.
- Important symbols/config: `events-y += events_base.o events_2l.o events_fifo.o`.
- Dependencies/integration: selected from parent `drivers/xen/Makefile`; indicates both 2-level and FIFO ABI implementations are always built into the events composite.
- Risks: runtime selection, not build-time exclusion, determines which ABI implementation is active.
- Study notes: useful index before reading `events_2l.c`.

## `sources/bpf-next/drivers/xen/events/events_2l.c`
- Purpose: 2-level ABI implementation for Xen event channels, including masking, pending-bit management, CPU binding, event scanning, and debug dumping.
- Important symbols/config: per-CPU `cpu_evtchn_mask`, core ops like `evtchn_2l_mask/unmask/is_pending/set_pending`, event loop `evtchn_2l_handle_events()`, debug IRQ handler `xen_debug_interrupt()`, and registration through `xen_evtchn_2l_init()`.
- Dependencies/integration: Xen shared info page (`evtchn_pending`, `evtchn_mask`, `evtchn_pending_sel`), generic IRQ delivery (`generic_handle_irq`, `handle_irq_for_port()`), and `events_internal.h` runtime dispatch through `evtchn_ops`.
- Risks: correctness depends on exact memory ordering and bit operations; `evtchn_2l_unmask()` has a subtle fast path versus hypercall slow path split, especially for HVM; the event-scanning logic maintains per-CPU cursors for fairness and must not miss reasserted events.
- Study notes: read the large comment above `evtchn_2l_handle_events()` carefully; the two-level selector/pending scheme is the key abstraction here.
