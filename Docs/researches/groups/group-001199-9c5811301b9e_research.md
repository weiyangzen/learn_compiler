## `sources/bpf-next/drivers/clocksource/timer-tegra.c`
- Purpose: early-init Tegra timer driver providing per-CPU clockevents, a 1 MHz clocksource/sched_clock, and a suspend-nonstop RTC-backed clocksource on Tegra20-class parts.
- Important symbols: `tegra_to` is the per-CPU `timer_of` template; `tegra_init_timer()` does DT init, microsecond-divider programming, IRQ setup, clocksource registration, and CPU hotplug registration; `suspend_rtc_clocksource` exposes RTC milliseconds via `tegra_rtc_read_ms()`.
- Hardware/config assumptions: the `usec_config` switch hardcodes accepted parent clock rates and programs `TIMERUS_USEC_CFG` to derive 1 MHz; Tegra20 maps CPUs to `TIMER1..4`, later SoCs use `TIMER10+`.
- Dependencies: Linux `timer-of` helpers, DT IRQ/address parsing, `clockevents_config_and_register()`, `clocksource_mmio_init()`, `sched_clock_register()`, and CPU hotplug state `CPUHP_AP_TEGRA_TIMER_STARTING`.
- Integration role: registered through `TIMER_OF_DECLARE()` for `"nvidia,tegra210-timer"`, `"nvidia,tegra20-timer"`, and `"nvidia,tegra20-rtc"`; intended to outrank ARM TWD/arch timers on affected SoCs.
- Risks: unsupported parent frequencies fail probe with `-EINVAL`; the RTC path explicitly warns about races with the separate `tegra_rtc` driver on RTC shadow registers; cleanup relies on freeing any per-CPU IRQ mappings after partial init failure.
- Study notes: the timer uses an `n+1` countdown encoding, so `set_next_event()` writes `cycles - 1`; min/max clockevent limits are chosen to match that hardware quirk.

## `sources/bpf-next/drivers/clocksource/timer-tegra186.c`
- Purpose: platform driver for Tegra186/Tegra234 timer blocks exposing three clocksources (`tsc`, `osc`, `usec`) and one watchdog built on a preconfigured timer.
- Important symbols: `struct tegra186_timer` owns MMIO base and registered clocksources; `tegra186_wdt_create()` reconstructs watchdog state from `WDTCR`; `tegra186_timer_tsc_read()` does an atomic-ish 56-bit read by rereading high bits.
- SoC configuration: `tegra186_timer_soc` only carries `num_timers`/`num_wdts`; match table selects between Tegra186 and Tegra234 layouts for watchdog register offsets.
- Dependencies: platform bus, OF match data, Linux clocksource and watchdog subsystems, PM ops for watchdog re-enable on resume.
- Integration role: registered as `module_platform_driver(tegra186_wdt_driver)` for `"nvidia,tegra186-timer"` and `"nvidia,tegra234-timer"`.
- Risks: `platform_get_irq(pdev, 0)` is called but its value is discarded; `struct tegra186_tmr.hwirq` is initialized to `0` and never updated in this file, so `tegra186_wdt_enable()` always unmasks `TKEIE(...0)`; `num_wdts` is stored but unused in the visible code.
- Study notes: watchdog timeout semantics are non-obvious: the timer is programmed to one-fifth of the requested timeout and reset occurs on the fifth expiration, which explains the `get_timeleft()` reconstruction logic.

## `sources/bpf-next/drivers/clocksource/timer-ti-32k.c`
- Purpose: minimal OMAP/TI 32 KHz counter driver registering a persistent clocksource and `sched_clock`.
- Important symbols: global `ti_32k_timer` contains MMIO base, chosen counter register, and clocksource descriptor; `ti_32k_timer_init()` selects legacy vs “highlander” counter offset using revision scheme bits.
- Configuration details: `CLOCK_SOURCE_SUSPEND_NONSTOP` is added on all machines except `"ti,am43"`; `ti_32k_timer_module_init()` conditionally enables parent `fck`/`ick` clocks and clears a `ti,sysc` control register to force active idle behavior.
- Dependencies: OF MMIO/clock helpers, `clocksource_register_hz()`, `sched_clock_register()`.
- Integration role: early boot registration via `TIMER_OF_DECLARE(ti_32k_timer, "ti,omap-counter32k", ...)`; other TI timer code checks for this compatible to decide whether a DMTimer clocksource is needed.
- Risks: clock enabling has no paired teardown, which is fine for early boot but means this is not a reusable runtime driver; behavior depends on parent-node compatibility with `"ti,sysc"`.
- Study notes: this file is the canonical “always-on slow clocksource” counterpart to the larger DMTimer system-timer selection logic.

## `sources/bpf-next/drivers/clocksource/timer-ti-dm-systimer.c`
- Purpose: early-boot system-timer selector for TI DMTimers, choosing which DT timer instance becomes clocksource, clockevent, or per-CPU fallback timer.
- Important symbols: global `counter_32k`, `clocksource`, and `clockevent` cache one-time selection; `dmtimer_systimer_select_best()` combines 32 KHz counter detection, always-on timer discovery, and first-available fallback; `dmtimer_systimer_setup()` maps/register-configures a timer instance.
- Configuration rules: preferred timers must be DT-marked with `ti,no-reset-on-init` and `ti,no-idle`; non-secure timers also require `assigned-clocks` and `assigned-clock-parents`; DSP/PWM timers are excluded.
- Dependencies: OF matching and address translation, timer register layout constants from `clocksource/timer-ti-dm.h`, `of_clk_set_defaults()`, `cpuhp_setup_state()`, and `TIMER_OF_DECLARE()` hooks for many TI compatibles.
- Integration role: turns raw DMTimer IP blocks into the kernel’s system clockevent/clocksource before the generic `timer-ti-dm` platform driver claims them; also carries DRA7 per-CPU timer quirk handling.
- Risks: several quirks are keyed by exact machine compatibles and physical addresses, so DT mistakes can silently change timer selection; cleanup is intentionally minimal because this is boot-time infrastructure, not a removable driver.
- Study notes: clocksource vs clockevent selection is policy-heavy: if a usable 32 KHz counter exists, DMTimer usually only supplies clockevent; `am43` and certain OMAP3 boards force DMTimer clocksource paths.

## `sources/bpf-next/drivers/clocksource/timer-ti-dm.c`
- Purpose: full OMAP/TI dual-mode timer platform driver exposing a reusable COMEDI-like timer API to other kernel drivers, with runtime PM, context save/restore, timer allocation, and clock parent control.
- Important symbols: `struct dmtimer` tracks MMIO layout, errata, PM state, reservation, and notifiers; `dmtimer_read()`/`dmtimer_write()` abstract posted vs non-posted access; `_omap_dm_timer_request()` allocates timers by id/capability/node/any from a global list.
- Key configuration/errata: OMAP3+/AM33xx use `OMAP_TIMER_ERRATA_I103_I767`, disabling posted mode when counter reads are possible; `omap_timer_match[]` supplies platform data for errata and ops; OMAP1 uses a legacy pdata callback for clock source switching.
- Dependencies: platform bus, runtime PM, CPU cluster PM notifiers, common clock framework, DT match data, and register definitions from `clocksource/timer-ti-dm.h`.
- Integration role: generic low-level service layer for PWM/remoteproc/other TI drivers plus the early system-timer code in `timer-ti-dm-systimer.c`; probe adds each timer to a global registry used by request/free helpers.
- Risks: start/stop semantics rely on balanced runtime-PM ownership; allocation/reservation is list-based and stateful, so misuse of request/free APIs can strand timers; behavior differs substantially between legacy non-DT and DT paths.
- Study notes: follow `omap_dm_timer_probe()` first, then `omap_dm_timer_prepare()`, then the exported ops table `dmtimer_ops`; the file splits “core timer service” from “system timer selection” cleanly.

## `sources/bpf-next/drivers/clocksource/timer-versatile.c`
- Purpose: tiny sched_clock-only initializer for Versatile/VExpress sysreg blocks.
- Important symbols: `versatile_sys_24mhz` caches the MMIO pointer; `versatile_sched_clock_init()` ioremaps the sysreg block, points at offset `SYS_24MHZ`, and registers a 32-bit 24 MHz sched_clock reader.
- Dependencies: OF MMIO mapping and `sched_clock_register()`.
- Integration role: early timer bootstrap via `TIMER_OF_DECLARE()` for `"arm,vexpress-sysreg"` and `"arm,versatile-sysreg"`.
- Risks: this file does not register a clocksource or clockevent, only sched_clock; `of_node_clear_flag(node, OF_POPULATED)` deliberately reopens the node for a later full driver probe.
- Study notes: useful as a reference for the smallest possible `TIMER_OF_DECLARE()` implementation.

## `sources/bpf-next/drivers/clocksource/timer-vt8500.c`
- Purpose: VT8500 timer driver exposing a 3 MHz 32-bit clocksource and a one-shot clockevent from a shared timer block.
- Important symbols: global `regbase`, static `clocksource`, and static `clockevent`; `vt8500_timer_read()` and `vt8500_timer_set_next_event()` poll access-status bits before touching counter/match registers.
- Configuration details: minimum event delta is `16` ticks, max registered event is `0xf0000000`; timer setup clears status, sets match to `~0`, and binds the clockevent to CPU0.
- Dependencies: OF MMIO/IRQ helpers, generic clocksource/clockevent APIs, `request_irq()`.
- Integration role: early-init driver via `TIMER_OF_DECLARE(vt8500, "via,vt8500-timer", ...)`.
- Risks: hardware access is timeout-polled with loop counts derived from `loops_per_jiffy`, so extremely slow or wedged hardware can still yield stale reads/writes; only one-shot mode is supported.
- Study notes: the driver treats the clocksource as authoritative when programming the next alarm, then rejects events that are already within `MIN_OSCR_DELTA` of expiry.

## `sources/bpf-next/drivers/clocksource/timer-zevio.c`
- Purpose: Zevio timer driver using timer1 as a one-shot clockevent and timer2 as a free-running 16-bit MMIO clocksource.
- Important symbols: `struct zevio_timer` bundles both timer channels, interrupt block, clock handle, and synthesized device names; `zevio_timer_set_event()` loads timer1 current value and starts countdown-to-match-zero mode.
- Configuration details: timer names are generated from the resource start address and OF node name; timer2 is started in incrementing “forever” mode and registered via `clocksource_mmio_init(..., 16, clocksource_mmio_readw_up)`.
- Dependencies: OF MMIO/IRQ/clock helpers, clockevent/clocksource APIs, `request_irq()`.
- Integration role: boot-time registration via `TIMER_OF_DECLARE(zevio_timer, "lsi,zevio-timer", ...)`.
- Risks: `request_irq()` failure only logs and does not abort clockevent registration; the return value of `clocksource_mmio_init()` is ignored; clockevent setup is conditional on both second MMIO resource and IRQ existing, so partial DT descriptions degrade silently.
- Study notes: this is a split-channel design with separate interrupt and counter register windows, unlike simpler single-block timer drivers.

## `sources/bpf-next/drivers/comedi/Kconfig`
- Purpose: Kconfig surface for the Comedi subsystem, defining the core module, default async-buffer sizes, driver families, helper libraries, and unit tests.
- Important configuration: top-level `COMEDI`; buffer defaults `COMEDI_DEFAULT_BUF_SIZE_KB` and `COMEDI_DEFAULT_BUF_MAXSIZE_KB`; family menus for misc, ISA/PC104, PCI, PCMCIA, USB, plus helper tristates like `COMEDI_8254`, `COMEDI_8255`, `COMEDI_ISADMA`, `COMEDI_MITE`, `COMEDI_NI_TIO`.
- Dependency structure: many board drivers `select` shared helper modules; bus families gate whole groups (`PCI`, `PCMCIA`, `USB`, `HAS_IOPORT`, `HAS_DMA`, `ISA_DMA_API`, etc.).
- Integration role: build-time control plane consumed by `drivers/comedi/Makefile` and by runtime defaults exposed as module parameters in `comedi_fops.c`.
- Risks: large combinatorial option set makes dependency mistakes easy; several helper symbols are hidden tristates that appear only through `select`, so debugging missing functionality often requires tracing indirect selections.
- Study notes: map family menus first, then helper modules, then tests; module names are consistently documented in help text and are useful when matching runtime artifacts back to config symbols.

## `sources/bpf-next/drivers/comedi/Makefile`
- Purpose: build wiring for the Comedi core and bus-specific helper modules.
- Important symbols: `ccflags-$(CONFIG_COMEDI_DEBUG) := -DDEBUG`; `comedi-y := comedi_fops.o range.o drivers.o comedi_buf.o`; `comedi-$(CONFIG_PROC_FS) += proc.o`.
- Dependency/build role: `obj-$(CONFIG_COMEDI)` builds the core `comedi.o` plus always descends into `kcomedilib/` and `drivers/`; PCI/PCMCIA/USB wrapper modules are built only when their family configs are enabled.
- Integration role: this file is the link between the Kconfig matrix and the actual object graph of the subsystem.
- Risks: debug logging is globally compile-time gated; omission of a family config simply drops that wrapper module from the build even if individual leaf drivers are enabled elsewhere.
- Study notes: the core is intentionally small here; most driver proliferation lives under `drivers/`.

## `sources/bpf-next/drivers/comedi/comedi_buf.c`
- Purpose: page-backed asynchronous ring-buffer implementation for Comedi, including allocation, DMA/non-DMA backing, mmap lifetime management, byte/sample accounting, and sample munging.
- Important symbols: `struct comedi_buf_map` refcounting via `kref`; `comedi_buf_map_alloc()` chooses `dma_alloc_coherent()` vs `get_zeroed_page()`; `_comedi_buf_write_alloc/free()` and `_comedi_buf_read_alloc/free()` update monotonic counters; `comedi_buf_write_samples()`/`comedi_buf_read_samples()` are higher-level exported helpers.
- Concurrency model: buffer state lives in `struct comedi_async`; fast paths use monotonic counts plus `smp_mb()/smp_rmb()/smp_wmb()` barriers instead of coarse locking; callers normally hold a “subdevice running” reference via `comedi_get_is_subdevice_running()`.
- Dependencies: `comedidev.h` types/macros, `comedi_internal.h`, DMA API, vmalloc/page allocation primitives.
- Integration role: used by `comedi_fops.c` for read/write/mmap and by low-level drivers that push/pull acquisition samples.
- Risks: resizing/freeing while mmapped is prevented elsewhere, not here; overflow handling truncates writes and sets `COMEDI_CB_OVERFLOW`; non-DMA pages are marked `PageReserved`, so teardown correctness depends on `comedi_buf_map_kref_release()`.
- Study notes: understand the four count fields first (`buf_write_alloc_count`, `buf_write_count`, `buf_read_alloc_count`, `buf_read_count`); the code tracks reservation, publication, consumption, and wraparound separately.

## `sources/bpf-next/drivers/comedi/comedi_fops.c`
- Purpose: main Comedi core character-device implementation covering minors, open/close, ioctl ABI, async command lifecycle, sysfs buffer controls, read/write/poll/mmap, and 32-bit compat translation.
- Important symbols: `struct comedi_file` caches per-fd subdevice routing; run-state bits `COMEDI_SRF_*`; `do_cmd_ioctl()` arms async commands; `do_bufinfo_ioctl()` is the unlocked buffer-progress path; `comedi_open()`/`comedi_close()` manage module refs and per-file cleanup.
- Concurrency/control flow: `dev->mutex` serializes most state, `dev->attach_lock` protects against detach during I/O, `s->spin_lock` guards runflags and event flags, and `run_active/run_complete` refcount/completion prevent async command teardown while users or IRQ paths still touch it.
- ABI/configuration surface: module parameters expose default buffer sizes; sysfs attrs mirror read/write buffer sizes and maxima; compat handlers translate 32-bit `COMEDI_*` ioctls to native structs.
- Integration role: ties together `comedi_buf.c`, driver attach/detach hooks, exported helper APIs, proc/sysfs/class device registration, and the user-visible `/dev/comedi*` ABI.
- Risks: the public `comedi_event()` wrapper is visibly wrong in this excerpt, recursively calling `comedi_event()` instead of `_comedi_event()`, which would recurse indefinitely if reached; detach-vs-I/O correctness depends on careful lock ordering and repeated `detach_count` revalidation; ioctl handling trusts many low-level driver callbacks for correctness.
- Study notes: trace async data flow in this order: `COMEDI_CMD` -> `do_cmd_ioctl()` -> low-level `do_cmd()` -> IRQ-side event flags -> `_comedi_event()` -> `read()`/`write()` or `COMEDI_BUFINFO`; minor allocation and sysfs plumbing are separate concerns near the bottom of the file.

## `sources/bpf-next/drivers/comedi/comedi_internal.h`
- Purpose: private header for cross-file Comedi core interfaces.
- Important symbols: forward declarations for core structs; prototypes for buffer helpers, range ioctl helper, board/subdevice minor allocation, attach/detach paths, event/cancel helpers, and exported module-parameter globals.
- Configuration dependencies: `CONFIG_PROC_FS` controls whether `comedi_proc_init()` / `comedi_proc_cleanup()` are real declarations or empty inline stubs.
- Integration role: glue layer between `comedi_fops.c`, `comedi_buf.c`, `drivers.c`, and optional `proc.c`.
- Risks: this is purely declarative, so lifetime/locking contracts are implicit rather than encoded in types; several “internal” helpers have subtle preconditions that must be learned from implementation sites.
- Study notes: this header is a good map of subsystem boundaries, especially which functions are expected to be shared across multiple core translation units.

## `sources/bpf-next/drivers/comedi/comedi_pci.c`
- Purpose: PCI-specific utility layer for Comedi drivers, wrapping common enable/disable, detach, auto-config, and dual registration flows.
- Important symbols: `comedi_to_pci_dev()`, `comedi_pci_enable()/disable()`, `comedi_pci_detach()`, `comedi_pci_auto_config()/auto_unconfig()`, and `comedi_pci_driver_register()/unregister()`.
- Dependencies: PCI core, Comedi auto-config APIs, and `linux/comedi/comedi_pci.h`.
- Integration role: intended for low-level PCI Comedi drivers’ probe/remove and module init/exit paths; centralizes region claiming and generic detach cleanup.
- Risks: `comedi_pci_enable()`/`comedi_pci_disable()` are explicitly non-nestable; `pci_request_regions()` uses `dev->board_name`, so drivers must initialize that meaningfully before enabling; `comedi_pci_detach()` only handles the common case of a single `dev->mmio` mapping plus IRQ.
- Study notes: this file is deliberately thin; the real device-specific behavior lives in individual PCI Comedi drivers, while this layer standardizes the repetitive scaffolding.
