## `sources/bpf-next/drivers/watchdog/ie6xx_wdt.c`
- Purpose/integration: Platform watchdog driver for Intel Atom E6xx Super I/O-style I/O ports; registers a single global `watchdog_device` via `platform_driver`, with optional `debugfs` register dump support.
- Key symbols/dependencies: Hardware register sequencing hinges on `ie6xx_wdt_unlock_registers()`, `RR0/RR1`, `PV1/PV2`, `WDTCR`, `WDTLR`; module params `timeout`, `nowayout`, `resetmode`; depends on port I/O (`inb/outb/outl`), watchdog core, platform I/O resources, and `CONFIG_DEBUG_FS`.
- Risks/study notes: Driver state is global (`ie6xx_wdt_data`, `ie6xx_wdt_dev`), so it is effectively single-instance; critical writes require uninterrupted unlock sequences guarded by a spinlock; `ie6xx_wdt_stop()` returns raw `-1` instead of a standard errno and probe/remove rely on legacy `request_region`/manual cleanup.

## `sources/bpf-next/drivers/watchdog/imgpdc_wdt.c`
- Purpose/integration: OF/platform watchdog for Imagination PDC hardware; exposes normal watchdog core operations plus restart, and derives bootstatus from hardware “tickle status”.
- Key symbols/dependencies: `PDC_WDT_CONFIG` encodes timeouts as powers of two clock cycles via `order_base_2()`, so `pdc_wdt_set_timeout()` rounds up; uses two enabled clocks (`sys`, `wdt`), memory-mapped registers, and `devm_watchdog_register_device()`.
- Risks/study notes: Requested timeout is not exact, only guaranteed to be at least the requested duration; max/min timeout depend on runtime clock rate validation; stop requires both clearing `ENABLE` and issuing a keepalive tickle, so hardware semantics matter for review.

## `sources/bpf-next/drivers/watchdog/imx2_wdt.c`
- Purpose/integration: Mainline i.MX2+ watchdog driver with DT matching across many SoCs, restart support, optional pretimeout IRQ handling, and suspend/resume integration.
- Key symbols/dependencies: Core control is through `WCR/WSR/WRSR/WICR/WMCR`; `imx2_wdt_setup()` programs timeout/reset mode, `imx2_wdt_ping()` writes the `0x5555/0xAAAA` service sequence, and `regmap` abstracts 16-bit register layout behind an MMIO clocked device.
- Risks/study notes: `imx2_wdt_set_timeout()` clamps hardware programming to `IMX2_WDT_MAX_TIME` but leaves `wdog->timeout` at the user value, relying on watchdog-core heartbeat handling via `max_hw_heartbeat_ms`; suspend behavior is SoC-dependent (`no_ping`, `fsl,suspend-in-wait`); restart path includes triple writes for i.MX6 erratum coverage.

## `sources/bpf-next/drivers/watchdog/imx7ulp_wdt.c`
- Purpose/integration: Watchdog driver for i.MX7ULP/i.MX8ULP/i.MX93 variants, using DT-provided per-SoC timing features and full start/stop/restart/suspend-noirq handling.
- Key symbols/dependencies: Unlock/refresh are hardware-sequenced through `UNLOCK` and `REFRESH` writes to `WDOG_CNT`; `WDOG_CS_ULK` and `WDOG_CS_RCS` polls gate reconfiguration; per-SoC behavior is carried in `struct imx_wdt_hw_feature`.
- Risks/study notes: Register updates disable local IRQs around unlock windows and then poll for state convergence with bounded retries; effective timeout units vary by SoC clock rate/prescaler; restart intentionally spins forever after programming a 1-second timeout, assuming hardware reset will arrive.

## `sources/bpf-next/drivers/watchdog/imx_sc_wdt.c`
- Purpose/integration: i.MX system-controller-backed watchdog front-end; Linux talks to SC firmware using SMC calls instead of programming local watchdog registers.
- Key symbols/dependencies: Operations map to `IMX_SIP_TIMER_*` SMC subcommands for start/stop/ping/set timeout/pretimeout; pretimeout delivery is wired through SCU IRQ notifier registration (`imx_scu_irq_group_enable`, `imx_scu_irq_register_notifier`).
- Risks/study notes: Running-state detection is side-effectful (`imx_sc_wdt_is_running()` tries `START_WDOG` and conditionally undoes it); pretimeout semantics are firmware-specific, including conversion from Linux pretimeout to firmware “time remaining”; the driver mutates the global `imx_sc_wdt_info.options` when pretimeout registration succeeds.

## `sources/bpf-next/drivers/watchdog/indydog.c`
- Purpose/integration: Legacy miscdevice `/dev/watchdog` driver for SGI IP22 hardware using `sgimc` registers directly, outside the modern watchdog-core registration path.
- Key symbols/dependencies: `indydog_start/stop/ping()` toggle `SGIMC_CCTRL0_WDOG` and clear `sgimc->watchdogt`; single-open enforcement is via `indydog_alive`; reboot notifier stops the watchdog on halt/down.
- Risks/study notes: Timeout is fixed at 30 seconds with minimal ioctl surface; there is no watchdog core abstraction, no DT/ACPI discovery, and no per-device state; unexpected close semantics are controlled only by `nowayout`.

## `sources/bpf-next/drivers/watchdog/intel-mid_wdt.c`
- Purpose/integration: Intel MID/Merrifield watchdog driver layered on SCU IPC, with a fixed 15-second pretimeout baked into the start message and a warning IRQ that panics the kernel.
- Key symbols/dependencies: `wdt_command()` sends IPC `IPC_WATCHDOG` subcommands through `intel_scu_ipc_dev_command_with_size()`, `mid_wdt_irq()` calls `panic("Kernel Watchdog")`, and platform data supplies probe hooks plus IRQ number.
- Risks/study notes: `watchdog_info` advertises `WDIOF_SETTIMEOUT` but `watchdog_ops` has no `.set_timeout`, so timeout mutability is limited to default/core state; watchdog is forcibly restarted in probe because firmware/U-Boot may leave it active with unknown settings; driver is hard-dependent on platform data and SCU IPC availability.

## `sources/bpf-next/drivers/watchdog/intel_oc_wdt.c`
- Purpose/integration: ACPI-matched Intel OC watchdog driver using a single I/O register block; supports lock-aware registration and preserves already-running hardware state.
- Key symbols/dependencies: Control register packs timeout (`INTEL_OC_WDT_TOV`), enable, reload, status bits, and one-time lock; `intel_oc_wdt_setup()` inspects lock/running status and adjusts exposed capabilities by editing a per-device copy of `watchdog_info`.
- Risks/study notes: The `heartbeat` module parameter description references `WDT_HEARTBEAT`, which is not defined in this file and is a visible compile-time issue; locked-but-disabled hardware causes probe failure, while locked-and-running hardware forces `nowayout` and disables `SETTIMEOUT`; raw port I/O is used via resource start address directly.

## `sources/bpf-next/drivers/watchdog/it8712f_wdt.c`
- Purpose/integration: Legacy miscdevice watchdog for the IT8712F Super-I/O, using the game-port base as a “Dog Food” reset source and explicit Super-I/O configuration cycles.
- Key symbols/dependencies: `superio_enter/exit/select`, `WDT_CONTROL/WDT_CONFIG/WDT_TIMEOUT`, `wdt_control_reg`, and `margin` drive configuration; revision detection changes timeout width from 8 to 16 bits.
- Risks/study notes: Driver depends on muxed access to the global Super-I/O config ports `0x2e/0x2f`; keepalive can be indirect via game-port reads (`WDT_RESET_GAME`); it uses the old miscdevice ioctl path and “magic close” handling instead of watchdog-core registration.

## `sources/bpf-next/drivers/watchdog/it87_wdt.c`
- Purpose/integration: Modern watchdog-core driver for many IT87xx Super-I/O families, with DMI quirks and dynamic chip capability detection.
- Key symbols/dependencies: Discovery is through Super-I/O `CHIPID/CHIPREV`; `_wdt_update_timeout()` selects seconds vs minutes and writes `WDTCFG/WDTVALLSB/WDTVALMSB`; `wdt_set_timeout()` rounds large timeouts to minute granularity.
- Risks/study notes: Hardware coverage is wide but model behavior is table-free and encoded in switch statements plus chip-specific special cases; restart/bootstatus are limited, but firmware-left-running state is detected and preserved; DMI quirking can reroute watchdog output through `PWRGD`.

## `sources/bpf-next/drivers/watchdog/ixp4xx_wdt.c`
- Purpose/integration: SoC watchdog driver for Intel IXP4xx timers, with a degraded restart-only mode for A0 IXP42x silicon.
- Key symbols/dependencies: Uses raw timer/watchdog registers at offsets `OSWT/OSWE/OSWK/OSST`, keyed writes with `IXP4XX_WDT_KEY`, and optional parent clock retrieval to compute rate-based timeouts.
- Risks/study notes: `dev->platform_data` is treated as the MMIO base instead of mapping a resource here, so integration depends on parent setup; A0 silicon intentionally registers dummy start/stop ops because normal watchdog behavior is broken; timeout max is computed from `U32_MAX / rate`.

## `sources/bpf-next/drivers/watchdog/jz4740_wdt.c`
- Purpose/integration: Ingenic JZ47xx watchdog driver using the TCU regmap exported by the parent and a dedicated watchdog clock.
- Key symbols/dependencies: `TCU_REG_WDT_TDR/TCNT/TCER` are accessed through `regmap`; probe forces the watchdog clock to the smallest achievable rate to maximize timeout range and computes `max_timeout = 0xffff / rate`.
- Risks/study notes: Timeout register is only 16-bit, so requested heartbeat is clamped by clock choice; start enables the clock every time and stop disables it, so power/clock sequencing matters; restart is implemented by programming timeout zero and starting, relying on hardware semantics.

## `sources/bpf-next/drivers/watchdog/keembay_wdt.c`
- Purpose/integration: Intel Keem Bay non-secure watchdog driver with both timeout and pretimeout IRQs, where secure firmware must clear interrupt state.
- Key symbols/dependencies: Memory-mapped non-secure registers (`TIM_WATCHDOG`, `TIM_WDOG_EN`, `TIM_WATCHDOG_INT_THRES`) are written only after a `WDT_UNLOCK`; timeout/pretimeout IRQ handlers use `arm_smccc_smc(WDT_INT_CLEAR_SMC, ...)`.
- Risks/study notes: Pretimeout handler disables future pretimeouts by setting pretimeout to zero before notifying; timeout IRQ forces `emergency_restart()`, so it acts as a hard escalation path; probe assumes the clock is already enabled and only reads its rate.

## `sources/bpf-next/drivers/watchdog/kempld_wdt.c`
- Purpose/integration: Kontron PLD watchdog driver with two-stage semantics mapped into Linux timeout + pretimeout, using the parent MFD (`kempld`) for register access and locking.
- Key symbols/dependencies: Stage registers are discovered dynamically by probing writable bytes; `kempld_wdt_set_stage_action()` and `kempld_wdt_set_stage_timeout()` map Linux operations to PLD stage actions (`RESET`, `NMI`, etc.) and prescaler-based counters.
- Risks/study notes: Hardware semantics differ from Linux API, so the driver translates pretimeout into “first stage duration” and final timeout into “second stage duration”; stage availability depends on writable register masks and feature bits (`KEMPLD_FEATURE_BIT_NMI`); suspend stores current enable state and replays stop/start on resume.

## `sources/bpf-next/drivers/watchdog/lantiq_wdt.c`
- Purpose/integration: Lantiq SoC watchdog driver with platform/DT matching and optional bootstatus extraction through syscon-backed reset-cause registers.
- Key symbols/dependencies: Watchdog access requires a two-password sequence via `LTQ_WDT_CR_PW1/PW2`; runtime is based on `clk_get_io()` divided by `LTQ_WDT_DIVIDER`; compatible-specific helpers read reset status from either `regmap` phandle style.
- Risks/study notes: Timeout programming writes raw `wdt->timeout * clk_rate` into a 16-bit reload field, so effective max timeout is tightly bound to runtime clock; if hardware is already enabled, probe immediately overwrites settings and marks `WDOG_HW_RUNNING`; there is no explicit `.set_timeout` op, so timeout changes are limited.

## `sources/bpf-next/drivers/watchdog/lenovo_se10_wdt.c`
- Purpose/integration: Lenovo SE10 watchdog driver created only on matching DMI systems; it talks to firmware/EC state via Super-I/O BRAM and command/data ports.
- Key symbols/dependencies: `set_bram()` writes `CUS_WDT_SWI/CFG`, `wdt_ping()` sends `CUS_WDT_FEED` over command port `0x6c/0x68`, and `get_chipID()` plus BRAM-base discovery use Super-I/O config port `0x2e`.
- Risks/study notes: `wdt_get_time()` returns `unsigned int` but uses `-EBUSY` on failure, which becomes a large positive value to callers; platform device creation is DMI-callback driven and global (`se10_pdev`); the code uses repeated `request_muxed_region()` for each port transaction, so contention handling is explicit but coarse.

## `sources/bpf-next/drivers/watchdog/lenovo_se30_wdt.c`
- Purpose/integration: DMI-gated Lenovo SE30 watchdog driver using an NCT6692 shared-memory window rather than simple I/O registers.
- Key symbols/dependencies: SHM transactions are encoded by `struct nct6692_reg` and `shm_get_ready()/read_shm_win()/write_shm_win()` against a mapped host-interface window; watchdog configuration uses module `0x10` and indexes `0x15/0x16`.
- Risks/study notes: Ping is a stop-feed-reenable sequence because hardware cannot refresh the active timer directly; SHM readiness is polled via changing transaction ID with bounded retries; as with SE10, platform creation is DMI-callback driven and singleton-like through a global `pdev`.

## `sources/bpf-next/drivers/watchdog/loongson1_wdt.c`
- Purpose/integration: Loongson watchdog driver with per-compatible register layout data (`ls1b` vs `ls2k0300`) and normal watchdog-core registration.
- Key symbols/dependencies: `struct ls1x_wdt_pdata` defines timer/set offsets and enable bit; timeout programming writes `clk_rate * min(timeout, max_hw_heartbeat)` and uses `max_hw_heartbeat_ms` so the core can service longer logical timeouts.
- Risks/study notes: There is no explicit bootstatus or already-running detection; restart is immediate by enabling, writing `1` to timer, then triggering `set`; suspend/resume simply stop/start active watchdogs without preserving count state.

## `sources/bpf-next/drivers/watchdog/lpc18xx_wdt.c`
- Purpose/integration: LPC18xx watchdog driver for hardware that cannot be disabled once enabled, so `.stop()` is emulated by an internal kernel timer that keeps feeding it.
- Key symbols/dependencies: Hardware sequence uses `WDMOD`, `TC`, `TV`, and a strict feed sequence `0xaa/0x55` protected by `spin_lock_irqsave()`; both register and watchdog clocks must be enabled in probe.
- Risks/study notes: Removal warns that hardware may reboot because the watchdog persists and timer-based feeding ends; restart intentionally performs an invalid feed sequence after enabling reset mode to force immediate reset; timeout limits are derived from a 24-bit downcounter plus fixed divide-by-4 prescaler.

## `sources/bpf-next/drivers/watchdog/m54xx_wdt.c`
- Purpose/integration: ColdFire M54xx legacy miscdevice watchdog that manipulates GPT registers directly and exposes the old `/dev/watchdog` ioctl model.
- Key symbols/dependencies: `wdt_enable()/disable()/keepalive()` program `MCF_GPT_GMS0` and `MCF_GPT_GCIR0`; state bits `WDT_IN_USE/WDT_OK_TO_CLOSE` guard single-open and magic-close behavior.
- Risks/study notes: Timeout range is hard-limited to 30 seconds in ioctl; unexpected close leaves the watchdog running and only pings it once; module init reserves only the GCIR register area and then registers a miscdevice, without watchdog-core registration.

## `sources/bpf-next/drivers/watchdog/machzwd.c`
- Purpose/integration: Legacy ZF-Logic watchdog driver for MachZ boards, exposing a miscdevice and using an internal software timer to service the short hardware watchdog until userspace stops pinging.
- Key symbols/dependencies: Two-stage hardware (`WD1`, `WD2`) is controlled through indexed I/O ports (`CONTROL`, `COUNTER_1`, `COUNTER_2`, `PULSE_LEN`); `zf_ping()` toggles `RESET_WD1` periodically while `next_heartbeat` tracks user activity.
- Risks/study notes: Action selection is configured through the `action` module parameter and translated by shifting `zf_action`; driver assumes no reliable hardware disable path and relies on timer-mediated servicing; all access is global and port-based, with no watchdog-core registration.

## `sources/bpf-next/drivers/watchdog/marvell_gti_wdt.c`
- Purpose/integration: Marvell GTI watchdog driver using a multi-timeout hardware model where first expiry is treated as pretimeout and final expiry resets the core domain.
- Key symbols/dependencies: `GTI_CWD_WDOG`, `GTI_CWD_INT*`, and `GTI_CWD_POKE` registers control timer mode, interrupt enable, and keepalive; `gti_wdt_settimeout()` forces `pretimeout = timeout / 3` and programs hardware counter fields in 1024-cycle units.
- Risks/study notes: Driver requires pretimeout to be nonzero and rejects start otherwise; `set_pretimeout()` is not independent, it recomputes total timeout as `pretimeout * 3`; maximum timeout is derived from register field width and clock rate, not a fixed constant.

## `sources/bpf-next/drivers/watchdog/max63xx_wdt.c`
- Purpose/integration: Platform/MMIO watchdog driver for Maxim MAX63xx supervisor chips with small discrete timeout tables and optional no-initial-delay selection.
- Key symbols/dependencies: Timeout choice comes from per-chip tables (`max6369_table`, `max6371_table`, `max6373_table`) via `max63xx_select_timeout()`; the MMIO byte contains `WDSET` and edge-triggered `WDI`, abstracted through `ping`/`set` callbacks.
- Risks/study notes: Exposed timeout is table-based and can only approximate the `heartbeat` module parameter; comments explicitly note actual hardware timing may be 2x-3x nominal; driver has no `.set_timeout` op, so timeout is fixed at probe-selected table entry.

## `sources/bpf-next/drivers/watchdog/max77620_wdt.c`
- Purpose/integration: PMIC-backed watchdog driver for MAX77620 and MAX77714 variants, using parent `regmap` and variant data to normalize register layout differences.
- Key symbols/dependencies: Variant struct supplies `ONOFF/CNFG_GLBL2/CNFG_GLBL3` offsets, `WDTC` ping mask, and enable bits; timeout selection is quantized to 2/16/64/128 seconds by writing `MAX77620_TWD_MASK`.
- Risks/study notes: Changing timeout requires a watchdog clear first, and the code follows that hardware rule explicitly; probe sets restart-on-expiry (`WD_RST_WK`) and auto-clear-in-sleep/off policy bits before registration; running-state detection is read from config register and only reflects PMIC state visible here.

## `sources/bpf-next/drivers/watchdog/mei_wdt.c`
- Purpose/integration: Intel MEI/iAMT watchdog client driver with a firmware-managed state machine, dynamic registration/unregistration, and optional debugfs state visibility.
- Key symbols/dependencies: Management Control messages are packed in `mei_wdt_start_request/response` and `mei_wdt_stop_request`, sent over `mei_cldev_send()/recv()`; internal states (`PROBE`, `START`, `RUNNING`, `NOT_REQUIRED`, etc.) gate watchdog-core ops and async RX handling.
- Risks/study notes: Registration is deferred until probe-time ping/response establishes whether firmware requires the watchdog; the global `wd_info.firmware_version` is mutated at probe, so it is shared across device instances; unregister-on-firmware-not-required is offloaded to a worker to avoid watchdog-core lock inversion.

## `sources/bpf-next/drivers/watchdog/mena21_wdt.c`
- Purpose/integration: GPIO-driven watchdog for MEN A21 boards, matched from DT and implemented via six GPIO lines for enable/speed/trigger/reset-cause inputs.
- Key symbols/dependencies: `GPIO_WD_ENAB/FAST/TRIG/RST0..RST2` define the interface; timeout selection is binary (`1` or `30` seconds) and drives the `FAST` line, while bootstatus is inferred from three reset GPIOs.
- Risks/study notes: Driver declares a per-device `drv->wdt` copy but actually registers the global static `a21_wdt`, so multi-instance behavior and per-device encapsulation are weak; transition from fast mode back to slow mode is intentionally forbidden; ping is a short pulse with `ndelay(10)` and depends on GPIO timing reliability.

## `sources/bpf-next/drivers/watchdog/menf21bmc_wdt.c`
- Purpose/integration: MEN BMC watchdog front-end layered on the parent I2C client, exposing watchdog-core ops through SMBus commands.
- Key symbols/dependencies: BMC commands `WD_ON/OFF/TRIG/TIME/STATE` and reset-reason register `RST_RSN` define the protocol; timeout is stored in 100 ms units in firmware, so `.set_timeout` multiplies seconds by 10.
- Risks/study notes: Probe reads existing BMC timeout first because firmware persists it across system restarts; shutdown forces watchdog off via SMBus regardless of nowayout policy visible here; bootstatus mapping is limited to a few hardcoded reason codes.

## `sources/bpf-next/drivers/watchdog/menz69_wdt.c`
- Purpose/integration: MCB-bus watchdog driver for the MEN z069 IP core, using memory resources obtained from the MCB framework.
- Key symbols/dependencies: `WTR` carries both enable and timeout count, `WVR` toggles between `0x5555` and `0xaaaa` for keepalive, and timeouts are expressed in 500 Hz ticks.
- Risks/study notes: Probe uses manual `watchdog_register_device()` rather than the devm variant and therefore pairs it with explicit unregister/release in `.remove`; timeout writes preserve the enable bit while replacing the counter field; no bootstatus or restart path is implemented.

## `sources/bpf-next/drivers/watchdog/meson_gxbb_wdt.c`
- Purpose/integration: Amlogic Meson GXBB/T7 watchdog driver with per-compatible reset-bit parameters and a 1 ms timebase programmed from the clock divider.
- Key symbols/dependencies: `CTRL`, `TCNT`, and `RSET` registers implement enable, timeout setup, and keepalive; per-SoC `wdt_params.rst` selects which reset-control bit to set in `CTRL`.
- Risks/study notes: If hardware is already running, probe preserves that fact and extends timeout to the maximum before reconfiguring timebase; `max_hw_heartbeat_ms` equals the raw setup field width, so very large user timeouts depend on watchdog-core handling; there is no explicit restart op, only start/stop/ping.

## `sources/bpf-next/drivers/watchdog/meson_wdt.c`
- Purpose/integration: Older Meson watchdog driver supporting Meson6/Meson8 variants through per-compatible masks/count units and a restart callback.
- Key symbols/dependencies: `MESON_WDT_TC` packs enable and terminal count, `MESON_WDT_RESET` is the keepalive register, and `struct meson_wdt_data` supplies the SoC-specific enable bit and count-unit scale.
- Risks/study notes: Probe unconditionally stops the watchdog before registration, unlike `meson_gxbb_wdt.c` which preserves a running watchdog; restart is an infinite loop repeatedly writing reset config and waiting for hardware reset; timeout range depends entirely on `terminal_count_mask / count_unit`.

## `sources/bpf-next/drivers/watchdog/mixcomwd.c`
- Purpose/integration: Legacy ISA-style watchdog driver for MixCom/FlashCOM cards, exposing `/dev/watchdog` via miscdevice and using an internal kernel timer because hardware cannot be stopped.
- Key symbols/dependencies: Card discovery probes a fixed I/O-port list with expected IDs; `mixcomwd_ping()` writes `55` to the watchdog port, and close behavior may arm `mixcomwd_timer` to keep feeding in-kernel every 5 seconds.
- Risks/study notes: Unexpected close leaves hardware running and warns loudly; status reporting mixes “device open” and “internal timer alive” into a simple bitmask; there is no watchdog-core registration or timeout configurability visible here.

## `sources/bpf-next/drivers/watchdog/mlx_wdt.c`
- Purpose/integration: Mellanox platform watchdog driver that interprets platform data descriptors to support several hardware watchdog types on top of a parent regmap.
- Key symbols/dependencies: `mlxreg_wdt_config()` scans `pdata->data[]` labels (`action`, `timeout`, `timeleft`, `ping`, `reset`) to bind register roles; `mlxreg_wdt_set_timeout()` has distinct code paths for type1 logarithmic timeouts, type2 byte timeouts, and type3 16-bit timeouts.
- Risks/study notes: Correct operation depends on platform-data label strings and feature bits rather than DT/ACPI parsing here; type1 timeout is rounded down to the closest power-of-two-backed value and then written back as the effective timeout; bootstatus comes from a reset-cause register only if platform data exposes it.

## `sources/bpf-next/drivers/watchdog/moxart_wdt.c`
- Purpose/integration: MOXART SoC watchdog driver with basic start/stop/set-timeout/restart operations, matched from DT and parameterized by clock rate.
- Key symbols/dependencies: Hardware is minimal: `REG_COUNT`, `REG_MODE`, `REG_ENABLE`; start/restart write `0x5ab9` to mode and `0x03` to enable while loading a count equal to `clock_frequency * timeout`.
- Risks/study notes: Probe defines a local `bool nowayout = WATCHDOG_NOWAYOUT` and there is no module parameter for nowayout in this file, so nowayout is effectively fixed despite the debug print and watchdog-core call; timeout changes only update software state until the next start; there is no ping op, so hardware cannot be refreshed without restart/start semantics.

## `sources/bpf-next/drivers/watchdog/mpc8xxx_wdt.c`
- Purpose/integration: Freescale/NXP MPC8xxx watchdog driver for several PowerPC families, using OF matching, big-endian register access, and watchdog-core ops for start/ping only.
- Key symbols/dependencies: `SWCRR/SWSRR` are the critical registers, with service sequence `0x556c/0xaa39`; per-compatible `mpc8xxx_wdt_type` supplies prescaler, whether hardware must already be enabled, and reset-status-mask decoding.
- Risks/study notes: Hardware can often only be enabled or disabled once after power-on, so the driver intentionally omits `.stop`; effective timeout is converted into a 16-bit `swtc` based on system frequency and prescaler, and `min_timeout` is later derived from the programmed heartbeat window; if firmware left it enabled, probe immediately starts servicing it.
