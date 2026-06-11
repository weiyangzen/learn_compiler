## `sources/bpf-next/drivers/w1/w1_netlink.c`
- Purpose: connector/netlink transport for the 1-Wire (`w1`) subsystem. It accepts userspace `cn_msg` requests, resolves masters/slaves, queues async work onto per-master threads, and emits replies/notifications.
- Important symbols: `struct w1_cb_block` is the central request/reply arena with refcounted lifetime and reply buffering state; `struct w1_cb_node` binds one async work item to a copied request message, target master/slave, and shared reply block.
- Reply path: `w1_reply_len`, `w1_reply_make_space`, `w1_netlink_setup_msg`, `w1_netlink_queue_cmd`, and `w1_netlink_queue_status` implement packet bundling/splitting. `W1_CN_BUNDLE` controls whether replies are aggregated or sent early.
- Command handling: `w1_process_command_master`, `w1_process_command_slave`, `w1_process_command_io`, and `w1_process_command_addremove` dispatch reads/writes/touch/reset/search/list/add/remove. `w1_get_slaves` either walks `dev->slist` or runs search callbacks that both update kernel state and append discovered ROM IDs.
- Dependencies/integration: depends on connector (`cn_add_callback`, `cn_netlink_send[_mult]`), internal w1 locking/data structures (`w1_masters`, `w1_search_master_id`, `w1_search_slave`, `w1_slave_found`, `w1_attach_slave_device`, bus/list mutexes), and async master threads (`dev->async_list`, `wake_up_process(dev->thread)`).
- Risks: heavy pointer arithmetic over packed variable-length messages; malformed lengths are checked, but correctness depends on many manual bounds calculations. `dev->priv` is temporarily used as per-request scratch state during async processing, so correctness depends on `bus_mutex` exclusion. Error/status encoding uses `(u8)-error`, so protocol consumers must understand errno folding into one byte.
- Study notes: the allocation strategy is worth tracing carefully: original request is copied into `block->request_cn`, `node->msg` points into that copy, and replies are built after the node array. `w1_cn_callback` has two phases: pre-scan to size allocations, then dispatch or immediate error reply.

## `sources/bpf-next/drivers/w1/w1_netlink.h`
- Purpose: protocol definition for w1 connector/netlink traffic between userspace and kernel.
- Important symbols: `enum w1_cn_msg_flags` currently defines `W1_CN_BUNDLE`; `enum w1_netlink_message_types` distinguishes notifications (`*_ADD`, `*_REMOVE`) from command-bearing messages (`W1_MASTER_CMD`, `W1_SLAVE_CMD`, `W1_LIST_MASTERS`).
- ABI structs: `struct w1_netlink_msg` carries message type, status, payload length, and either master ID or 8-byte slave ID; `struct w1_netlink_cmd` is the variable-length per-command record embedded in `w1_netlink_msg.data`.
- Dependencies/integration: includes `linux/connector.h` and `w1_internal.h`; kernel-only prototypes expose `w1_netlink_send`, `w1_init_netlink`, and `w1_fini_netlink`.
- Risks: this is ABI-facing layout code with flexible arrays and packed length semantics; any field change is protocol-sensitive. Comments note that a single connector payload may contain multiple `cn_msg` / `w1_netlink_msg` / `w1_netlink_cmd` objects when bundling is used.
- Study notes: command enum mixes bus I/O, topology enumeration, and synthetic slave add/remove operations; userspace parsers must treat `len` fields as authoritative.

## `sources/bpf-next/drivers/watchdog/Kconfig`
- Purpose: Kconfig menu for the watchdog framework, its core features, pretimeout governors, and a very large set of hardware/software watchdog drivers.
- Core configuration: `WATCHDOG` gates the subsystem; `WATCHDOG_CORE` enables the shared framework; `WATCHDOG_NOWAYOUT`, `WATCHDOG_HANDLE_BOOT_ENABLED`, `WATCHDOG_OPEN_TIMEOUT`, `WATCHDOG_SYSFS`, and `WATCHDOG_HRTIMER_PRETIMEOUT` tune framework behavior.
- Pretimeout governance: `WATCHDOG_PRETIMEOUT_GOV`, the governor selection tristates, and the default-governor `choice` determine whether watchdog pretimeout events map to noop/panic behavior.
- Driver selection pattern: most drivers `select WATCHDOG_CORE`, add platform-specific `depends on`, and document module names. Some are `bool` because modularization is impossible or unsafe on that platform.
- Dependencies/integration: architecture sections mirror `drivers/watchdog/Makefile`; Kconfig symbols directly control object inclusion and sometimes secondary selects such as `REGMAP`, `RESET_CONTROLLER`, `MFD_SYSCON`, or `ACPI_WATCHDOG`.
- Risks: dependency expressions are nontrivial and determine build visibility and link composition. A few defaults are architecture-conditional (`default ARCH_*`, `default y if ...`), which affects defconfig behavior materially.
- Study notes: this file is the authoritative source for driver availability and framework feature knobs; pair each `CONFIG_*` with `drivers/watchdog/Makefile` to understand final object composition.

## `sources/bpf-next/drivers/watchdog/Makefile`
- Purpose: build map from `CONFIG_*` symbols to watchdog core objects and individual driver objects.
- Core composition: `watchdog.o` is an aggregate made from `watchdog_core.o` and `watchdog_dev.o`, with optional `watchdog_pretimeout.o` and `watchdog_hrtimer_pretimeout.o`.
- Governor objects: `pretimeout_noop.o` and `pretimeout_panic.o` are standalone objects selected by dedicated config symbols.
- Driver integration: each `obj-$(CONFIG_...) += file.o` line wires the corresponding Kconfig symbol to a module/built-in object. `octeon-wdt` is the visible multi-object exception via `octeon-wdt-y := ...`.
- Organization: comments mirror Kconfig’s architecture/grouping sections, which helps locate drivers but has no build effect.
- Risks: symbol/file mismatches would silently break inclusion; this file is also the source of final module names where they differ from Kconfig prose. Ordering only matters for composite objects, not for most standalone drivers.
- Study notes: use this file to confirm whether a driver uses the watchdog core framework or older miscdevice-style code only indirectly; framework users still usually appear here as one object.

## `sources/bpf-next/drivers/watchdog/acquirewdt.c`
- Purpose: legacy miscdevice watchdog driver for Acquire SBC hardware controlled solely by two I/O ports.
- Important symbols/config: module params `wdt_stop`, `wdt_start`, and `nowayout`; hardware model is simple `inb_p(wdt_start)` to arm/ping and `inb_p(wdt_stop)` to disable. `WATCHDOG_HEARTBEAT` is fixed at 0 because the driver cannot discover/change jumper-selected timeout.
- Userspace API: implements `/dev/watchdog` with legacy `file_operations`, magic close via `'V'`, and watchdog ioctls for support, status, enable/disable, keepalive, and timeout query.
- Dependencies/integration: uses `miscdevice`, `platform_device_register_simple`, and `platform_driver_probe` as a lightweight registration shell around raw I/O port ownership via `request_region`.
- Risks: no hardware probing; wrong module params can hit arbitrary I/O ports. Timeout is hardware-jumpered and opaque to software, so reported timeout is not meaningful. `WDIOC_SETTIMEOUT` is unsupported.
- Study notes: this is an older non-framework watchdog style. Compare with newer `watchdog_device` drivers to see the migration path from ad hoc miscdevice implementations.

## `sources/bpf-next/drivers/watchdog/advantech_ec_wdt.c`
- Purpose: watchdog driver for Advantech systems with an ITE-based embedded controller accessed through EC command/data ports.
- Important symbols/config: fixed EC I/O region `0x299-0x29a`, EC commands (`EC_CMD_WDT_START/STOP/RESET`, `EC_CMD_COMM`) and register selectors for enable/reset delays. Module param `timeout` is bounded by `MIN_TIME..MAX_TIME`.
- Hardware protocol: `adv_ec_wdt_timing_gate` enforces a 10 ms minimum delay between EC I/O accesses; all `inb/outb` go through wrappers. `adv_ec_wdt_set_timeout` programs EC delay registers in 100 ms units.
- Dependencies/integration: modern watchdog core driver using `struct watchdog_device`, `watchdog_ops`, `devm_watchdog_register_device`, and `isa_register_driver`. Startup probes EC presence by issuing `EC_CMD_EC_PROBE` and checking `EC_MAGIC`.
- Risks: timing requirements are critical; bypassing wrappers would likely break hardware communication. Probe is ISA/port based and assumes the EC responds exactly as expected. Timeout programming silently truncates to 16-bit split fields after scaling.
- Study notes: unlike the older miscdevice drivers nearby, this one cleanly uses framework helpers such as `watchdog_init_timeout`, `watchdog_stop_on_reboot`, and `watchdog_stop_on_unregister`.

## `sources/bpf-next/drivers/watchdog/advantechwdt.c`
- Purpose: legacy Advantech SBC watchdog using direct I/O port access, with software-configurable timeout written to the start port.
- Important symbols/config: module params `wdt_stop`, `wdt_start`, `timeout`, `nowayout`; `advwdt_ping` writes the timeout value directly to `wdt_start`, and `advwdt_disable` reads `wdt_stop`.
- Userspace API: miscdevice `/dev/watchdog` with magic close, `WDIOC_SETTIMEOUT` support via `advwdt_set_heartbeat`, and enable/disable operations in `WDIOC_SETOPTIONS`.
- Dependencies/integration: raw `request_region` ownership plus platform-device scaffolding, like `acquirewdt.c`; no `struct watchdog_device` usage.
- Risks: no probing and board manuals must be correct, especially because comments note some platforms use different stop ports. Timeout range is hard-limited to `1..63`; out-of-range values fall back to the default at probe time.
- Study notes: functional shape closely mirrors `acquirewdt.c`, but this hardware exposes a programmable timeout and uses `outb_p()` rather than pure read-based arm/stop behavior.

## `sources/bpf-next/drivers/watchdog/airoha_wdt.c`
- Purpose: platform watchdog driver for Airoha EN7581, implemented as a special use of timer3 MMIO registers.
- Important symbols/config: control bits in `TIMER_CTRL`, load/current value registers, reload bit `WDT_RLD`, module params `heartbeat` and `nowayout`. `struct airoha_wdt_desc` stores MMIO base and derived watchdog clock.
- Hardware behavior: `start` enables timer, watchdog, and interrupt bits, then writes `timeout * wdt_freq` to the load register. `ping` sets reload. `get_timeleft` divides the current counter by the watchdog frequency.
- Dependencies/integration: DT-compatible `"airoha,en7581-wdt"`, bus clock via `devm_clk_get_enabled("bus")`, watchdog core registration, and suspend/resume PM ops that stop/restart the active watchdog.
- Risks: `max_timeout` is derived from a 32-bit field and bus clock rate; the comment’s “28 seconds” example is hardware-specific, so actual max depends on runtime clocking. `set_timeout` restarts hardware if already active, which can transiently alter countdown state.
- Study notes: this is a straightforward framework-style MMIO watchdog; the main hardware quirk is that watchdog frequency is half the bus clock.

## `sources/bpf-next/drivers/watchdog/alim1535_wdt.c`
- Purpose: legacy PCI-config-space watchdog driver for the ALi M1535/7101 PMU combination.
- Important symbols/config: module params `timeout`, `nowayout`; internal `ali_timeout_bits` encodes sub-minute, minute, or five-minute granularity into PCI config register `0xCC`. `ali_lock` serializes hardware access.
- Hardware operations: `ali_start` sets count bits plus reset enable bit 25, `ali_stop` clears both, `ali_settimer` maps seconds into the chipset’s compressed encoding.
- Dependencies/integration: not a `pci_driver`; instead it manually scans PCI IDs in `ali_find_watchdog`, enables the PMU device, then exposes `/dev/watchdog` via miscdevice and stops the watchdog on reboot/halt via notifier.
- Risks: manual PCI discovery means ownership is outside normal driver binding. Timeout encoding is coarse and truncated for larger values. Restarting/pinging is implemented as a full reprogram, not a dedicated reload register.
- Study notes: this file shows an older pattern where `MODULE_DEVICE_TABLE(pci, ...)` exists only for modalias export, not for active PCI driver registration.

## `sources/bpf-next/drivers/watchdog/alim7101_wdt.c`
- Purpose: ALi M7101 watchdog driver for hardware with a very short native timeout, so the kernel self-pings it on a timer and userspace only extends a higher-level heartbeat deadline.
- Important symbols/config: module params `timeout`, `use_gpio`, `nowayout`; `WDT_INTERVAL` schedules kernel refresh roughly every 250 ms; `next_heartbeat` is the userspace liveness deadline.
- Hardware operations: `wdt_timer_ping` periodically disarm/arms bit `ALI_WDT_ARM` in PCI config byte `0x92`, optionally toggling a GPIO bit for old cobalt boards. `wdt_change`, `wdt_startup`, and `wdt_turnoff` manage this loop.
- Dependencies/integration: miscdevice API, reboot notifier, restart handler, and manual PCI device lookup. The restart handler intentionally enables the watchdog then spins forever so hardware reset performs reboot.
- Risks: correctness depends on the kernel timer continuing to run; if it stops, hardware expires quickly. `fop_close` intentionally leaves the timer active on unexpected close. The driver mutates `nowayout` to `1` on old revisions with `use_gpio`, which changes runtime semantics.
- Study notes: this file is structurally different from most watchdog drivers because the hardware timeout is too short for direct userspace servicing.

## `sources/bpf-next/drivers/watchdog/apple_wdt.c`
- Purpose: Apple SoC watchdog driver using WD1 of a multi-watchdog MMIO block, with restart support.
- Important symbols/config: MMIO layout for WD0/WD1/WD2, control bits `APPLE_WDT_CTRL_*`, and `APPLE_WDT_TIMEOUT_DEFAULT`. `struct apple_wdt` holds register base and reference clock rate.
- Hardware behavior: start/ping both zero `WD1_CUR_TIME`; timeout is enforced by programming `WD1_BITE_TIME = clk_rate * seconds`. Restart writes bite time `0`, enables reset, flushes, and busy-waits 150 ms for SoC reset.
- Dependencies/integration: DT-compatible `"apple,wdt"`, enabled clock via `devm_clk_get_enabled`, watchdog core registration, PM suspend/resume, and restart priority 128.
- Risks: `set_timeout` caps the programmed hardware bite time to `max_hw_heartbeat_ms`, but leaves `wdd->timeout` at the requested value; framework-assisted pings are therefore required for oversized requested timeouts. Only WD1 is used even though the comments describe richer WD0 capabilities.
- Study notes: boot-time detection of already-running hardware is done by checking `APPLE_WDT_CTRL_RESET_EN` and setting `WDOG_HW_RUNNING`.

## `sources/bpf-next/drivers/watchdog/arm_smc_wdt.c`
- Purpose: watchdog frontend where the real watchdog is implemented behind ARM Secure Monitor Calls.
- Important symbols/config: SMC call numbers `SMCWD_*`, default function ID from DT property `arm,smc-id` or fallback `0x82003D06`, module params `timeout` and `nowayout`.
- Call layer: `smcwd_call` marshals requests via `arm_smccc_smc` and translates PSCI-style return codes into Linux errors. `SMCWD_INIT` returns min/max/current timeout in result registers.
- Dependencies/integration: DT-compatible `"arm,smc-wdt"`, watchdog core registration, optional `get_timeleft` support selected dynamically based on whether `SMCWD_GET_TIMELEFT` succeeds or returns `-ENODATA`.
- Risks: driver behavior depends entirely on firmware ABI correctness. `smcwd_get_timeleft` ignores `smcwd_call`’s return value and instead interprets `res.a0`, so error handling is firmware-contract-sensitive. No MMIO or local enforcement exists if firmware lies.
- Study notes: this is a clean example of a “transport-only” watchdog driver where state and policy mostly live in EL3/firmware.

## `sources/bpf-next/drivers/watchdog/armada_37xx_wdt.c`
- Purpose: Marvell Armada 37xx watchdog driver using one hardware counter as the watchdog and another as a retrigger source.
- Important symbols/config: counter control/count register macros, `CNTR_ID_RETRIGGER` = 0 and `CNTR_ID_WDOG` = 1, `WDT_TIMER_SELECT` in a syscon block. Module params `timeout` and `nowayout`.
- Hardware design: counter 1 is the active watchdog; counter 0 is configured so an end-count event retriggers counter 1. `ping` works by disable/enable of counter 0, avoiding disable/re-enable of the true watchdog.
- Dependencies/integration: platform MMIO resource plus a syscon regmap referenced by phandle `"marvell,system-controller"`, enabled clock, watchdog core registration, and system sleep PM ops.
- Risks: the dual-counter scheme is subtle and hardware-specific; mistakes in counter mode/prescaler programming would silently break keepalive behavior. `max_timeout` is exposed as `UINT_MAX` seconds because counters are 64-bit, so userspace-visible range is huge and tied to clock math.
- Study notes: `armada_37xx_wdt_is_running` checks both timer selection and `CNTR_CTRL_ACTIVE`, which is how probe preserves bootloader-started watchdog state.

## `sources/bpf-next/drivers/watchdog/asm9260_wdt.c`
- Purpose: watchdog driver for the Alphascale ASM9260 with selectable timeout action modes.
- Important symbols/config: watchdog mode bits in `HW_WDMOD`, timer constant/value/feed registers, fixed clock target `CLOCK_FREQ = 1 MHz`, and DT property `"alphascale,mode"` selecting `hw`, `sw`, or `debug`.
- Hardware behavior: feed sequence is fixed `0xaa` then `0x55`. Disabling is impossible directly, so `asm9260_wdt_disable` resets the watchdog block via reset controller. For software-reset mode the IRQ handler escalates to `asm9260_wdt_sys_reset`.
- Dependencies/integration: two clocks (`mod`, `ahb`), exclusive reset control `"wdt_rst"`, optional IRQ, watchdog core registration with restart handler semantics embedded in `watchdog_ops.restart`.
- Risks: timeout range depends on actual clock rate after divider; wrong clock setup invalidates time calculations. Non-hardware-reset modes rely on interrupt delivery. `asm9260_wdt_sys_reset` intentionally writes a bad feed pattern after a valid one to force reset, which is a hardware-specific sequence worth preserving exactly.
- Study notes: this driver uses `devm_add_action_or_reset` to pair clock enables with cleanup, a good pattern for resource hygiene.

## `sources/bpf-next/drivers/watchdog/aspeed_wdt.c`
- Purpose: Aspeed BMC watchdog driver family covering AST2400/2500/2600/2700 with SoC-specific reset routing, external pulse configuration, optional pretimeout IRQs, and boot-source interaction.
- Important symbols/config: per-SoC `struct aspeed_wdt_config` describes reset-width field layout, pretimeout bit placement, and SCU reset-status semantics. Control register bits govern reset mode, external signal, secondary boot, and 1 MHz clocking.
- Hardware behavior: `aspeed_wdt_enable` rewrites control/reload/restart atomically enough for this hardware; `set_pretimeout` programs interrupt threshold bits into the control register when supported. Restart uses a short 128 ms timeout and waits 1 s.
- Dependencies/integration: DT compatibles select config tables; syscon lookup is used to read/clear reset cause from the SCU; optional IRQ registration enables `WDIOF_PRETIMEOUT`; sysfs group `access_cs0` is conditionally exposed for alternate-boot recovery behavior.
- Risks: this driver multiplexes many SoC variants and boot/reset policies, so DT properties materially change semantics (`aspeed,reset-type`, `aspeed,external-signal`, `aspeed,alt-boot`, `aspeed,reset-mask`, pulse polarity/drive). Reset-width writes on newer SoCs require “magic” top-byte encodings, making accidental register writes hazardous.
- Study notes: `aspeed_wdt_update_bootstatus` is a key integration point because watchdog expiration can alter boot-source mapping, not just reset cause.

## `sources/bpf-next/drivers/watchdog/at91rm9200_wdt.c`
- Purpose: older AT91RM9200 watchdog driver using the system timer (`ST`) regmap and legacy miscdevice API.
- Important symbols/config: module param `wdt_time`, optional `nowayout`, restart handler `at91rm9200_restart_nb`, and global `regmap_st` for AT91 ST registers.
- Hardware behavior: start/stop/reload manipulate `AT91_ST_WDMR`/`AT91_ST_CR`; timeout calculation is based on the 256 Hz effective watchdog clock. Restart is implemented by programming reset enable and forcing a watchdog reset event.
- Dependencies/integration: obtains regmap from parent syscon node, registers `/dev/watchdog` miscdevice, and adds a restart handler. Suspend/shutdown stop the watchdog; resume restarts it only if the device was open.
- Risks: global singleton state (`regmap_st`, `at91wdt_miscdev.parent`, busy bit) means only one instance is supported. This is not a framework `watchdog_device`, so it bypasses newer watchdog-core behavior. Stop capability depends on `nowayout`.
- Study notes: contrast with `at91sam9_wdt.c`, which uses the watchdog framework and a timer-assisted keepalive model instead of this simpler open/close-triggered lifecycle.

## `sources/bpf-next/drivers/watchdog/at91sam9_wdt.c`
- Purpose: AT91SAM9 watchdog driver that accommodates one-time-programmable mode register behavior and potentially software-serviced fault interrupts.
- Important symbols/config: conversion macros between watchdog ticks and time, `struct at91wdt` containing a kernel timer and `next_heartbeat`, module params `heartbeat` and `nowayout`, and DT-driven `mr`/`mr_mask` programming.
- Hardware behavior: the hardware watchdog cannot be stopped once configured, so `stop` is a no-op. A kernel timer (`at91_ping`) periodically resets the hardware watchdog more often than userspace’s requested timeout, while userspace activity only updates `next_heartbeat`.
- Dependencies/integration: DT parsing (`atmel,max-heartbeat-sec`, `atmel,min-heartbeat-sec`, `atmel,watchdog-type`, `atmel,reset-type`, halt/disable flags), optional IRQ for software-watchdog mode, enabled slow clock, and watchdog core registration.
- Risks: comments explicitly warn that bootloader writes to the mode register can prevent Linux from changing timeout/configuration. The initialization path tries to rewrite `AT91_WDT_MR` only under narrow conditions (`tmp == WDT_MR_RESET`), so boot firmware state matters a lot. If the timer stops running, the machine will reset.
- Study notes: the driver’s effective model is “kernel pings hardware, userspace pings kernel deadline.” The min/max heartbeat derivation from programmed WDV/WDD fields is central to understanding its timing guarantees.

## `sources/bpf-next/drivers/watchdog/at91sam9_wdt.h`
- Purpose: register and bitfield definitions for AT91SAM9/SAM9X60 watchdog blocks.
- Important symbols: control register `AT91_WDT_CR` with restart key, mode register fields (`AT91_WDT_WDV`, `AT91_WDT_WDD`, `AT91_WDT_WDRSTEN`, `AT91_WDT_WDRPROC`, halt bits), status bits (`AT91_WDT_WDUNF`, `AT91_WDT_WDERR`), and SAM9X60-specific period/window/interrupt definitions.
- Dependencies/integration: included by `at91sam9_wdt.c`; macros such as `AT91_WDT_SET_WDV/WDD` and `AT91_SAM9X60_SET_COUNTER` are ABI-to-register helpers.
- Risks: this header mixes common and SAM9X60-specific fields in the same namespace; callers must know which SoC variant actually implements which bits/registers.
- Study notes: comments indicate it is derived from multiple datasheets, which explains the coexistence of legacy and newer register definitions.

## `sources/bpf-next/drivers/watchdog/ath79_wdt.c`
- Purpose: Atheros AR71xx/AR724x/AR913x watchdog driver with legacy miscdevice interface over a simple MMIO watchdog.
- Important symbols/config: `WDOG_REG_CTRL`, `WDOG_REG_TIMER`, action bits including `WDOG_CTRL_ACTION_FCR`, module params `timeout` and `nowayout`, and boot-status extraction from `WDOG_CTRL_LAST_RESET`.
- Hardware behavior: `keepalive` writes `wdt_freq * timeout` to the timer register; `enable` writes the timeout, delays 2 µs so hardware latches it, then selects full-chip-reset action. `disable` sets action to none.
- Dependencies/integration: DT-compatible `"qca,ar7130-wdt"`, clock `"wdt"`, miscdevice `/dev/watchdog`, and raw open/write/ioctl flow instead of watchdog core registration.
- Risks: timeout max depends on clock rate and 32-bit register capacity. The 2 µs delay before enabling is hardware-mandated and easy to overlook. Because it is a legacy driver, it does not benefit from framework-managed boot-running semantics.
- Study notes: boot status is carried as `WDIOF_CARDRESET` if the last-reset bit is set in control register at probe.

## `sources/bpf-next/drivers/watchdog/bcm2835_wdt.c`
- Purpose: Broadcom BCM2835 watchdog driver that also doubles as a platform power-off mechanism on Raspberry Pi systems.
- Important symbols/config: PM block registers `PM_RSTC`, `PM_RSTS`, `PM_WDOG`, password constant `0x5a000000`, and conversion helpers between seconds and hardware ticks. Global `bcm2835_power_off_wdt` supports `pm_power_off`.
- Hardware behavior: start writes watchdog ticks then configures full reset in `PM_RSTC`; stop writes `PM_RSTC_RESET`. Restart uses a very short ~150 µs timeout. Poweroff marks a special halt pattern in `PM_RSTS` so firmware will not reboot after reset.
- Dependencies/integration: sits under a parent `bcm2835_pm` device and reuses its MMIO base, uses watchdog core registration, and conditionally installs a global `pm_power_off` handler if the parent DT node is a system power controller.
- Risks: firmware interpretation of `PM_RSTS` is part of the contract; misuse can affect reboot/boot partition behavior. `bcm2835_wdt_wdd` is a static global watchdog_device, so the driver assumes singleton usage.
- Study notes: this file is a good example of a watchdog driver that integrates with broader platform reset/poweroff semantics rather than only `/dev/watchdog`.

## `sources/bpf-next/drivers/watchdog/bcm47xx_wdt.c`
- Purpose: Broadcom BCM47xx watchdog driver that chooses between direct hardware servicing and a software-timer shim depending on hardware maximum timeout.
- Important symbols/config: module params `timeout`, `nowayout`; `WDT_SOFTTIMER_THRESHOLD` decides whether to emulate longer timeouts with a 1 Hz kernel timer and per-second hardware rearming.
- Hardware/software split: “hard” ops write requested timeout directly using platform-provided callbacks; “soft” ops use `soft_ticks` and `soft_timer` to keep a shorter hardware watchdog alive until the userspace deadline is reached.
- Dependencies/integration: relies on platform data `struct bcm47xx_wdt` from `<linux/bcm47xx_wdt.h>` for `timer_set`, `timer_set_ms`, `max_timer_ms`, and embedded `watchdog_device`. Uses watchdog core registration and restart priority 64.
- Risks: soft mode adds scheduler/timer dependence; if the kernel cannot run the 1 Hz timer, the machine resets earlier than userspace expects. Actual low-level hardware access is not visible here, so correctness depends on platform data callbacks.
- Study notes: probe-time selection of hard vs soft mode is the key architectural decision; the same userspace API maps to materially different servicing strategies.

## `sources/bpf-next/drivers/watchdog/bcm7038_wdt.c`
- Purpose: Broadcom 63xx/7038 watchdog driver using a command register with explicit start/stop magic sequences.
- Important symbols/config: `WDT_START_1/2` and `WDT_STOP_1/2` handshake values, `WDT_TIMEOUT_REG`, `WDT_CMD_REG`, optional clock source with fallback `WDT_DEFAULT_RATE`, and global `nowayout`.
- Hardware behavior: start programs timeout then writes the two start commands; stop writes the two stop commands. `set_timeout` explicitly stops and restarts because timeout cannot be changed while running.
- Dependencies/integration: DT compatibles `"brcm,bcm6345-wdt"` and `"brcm,bcm7038-wdt"`, optional platform data for clock name, watchdog core registration, and suspend/resume hooks that stop/start active hardware.
- Risks: endianness handling is special-cased for big-endian MIPS using raw accessors. `get_timeleft` reads from `WDT_CMD_REG`, which is unusual and hardware-specific. If the clock cannot be queried, timeout accuracy falls back to a fixed 27 MHz assumption.
- Study notes: this driver is mostly conventional except for the magic start/stop command protocol and the endian-sensitive register helpers.

## `sources/bpf-next/drivers/watchdog/bcm_kona_wdt.c`
- Purpose: Broadcom Kona secure watchdog driver with a “secure register” access pattern and optional debugfs diagnostics.
- Important symbols/config: control/count registers, `SECWDOG_WD_LOAD_FLAG` busy indication, resolution field handling (`SECWDOG_CLKS_SHIFT`, `SECWDOG_DEFAULT_RESOLUTION`), and static global `bcm_kona_wdt_wdd`.
- Hardware behavior: `secure_register_read` polls until the hardware clears the load flag, masking reserved bits. Timeout is represented as ticks with programmable resolution, so `set_resolution` and `set_timeout_reg` jointly determine range/precision.
- Dependencies/integration: DT-compatible `"brcm,kona-wdt"`, watchdog core registration, and optional debugfs (`CONFIG_BCM_KONA_WDT_DEBUG`) exposing control/current counts and maximum observed busy-loop iterations.
- Risks: many operations can fail with `-ETIMEDOUT` if the secure load flag never clears; callers generally propagate this. `get_timeleft` returns an `unsigned int` but directly returns negative error codes from `secure_register_read`, which will wrap if actually triggered.
- Study notes: this file is worth studying for its secure-register polling abstraction and for how resolution changes the watchdog’s effective maximum timeout without changing counter width.
