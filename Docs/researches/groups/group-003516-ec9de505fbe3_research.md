## `sources/bpf-next/drivers/watchdog/rave-sp-wdt.c`
- Purpose/integration: platform watchdog driver for Zodiac RAVE SP MCU, layered on parent `struct rave_sp` MFD transport via `rave_sp_exec()`. Registers as a watchdog core device and a reboot notifier because restart cannot be issued from atomic restart context over UART.
- Key symbols/config: `struct rave_sp_wdt_variant` abstracts protocol differences (`legacy` vs `rdu`) for timeout encoding and reset command shape; DT compatibles `zii,rave-sp-watchdog-legacy` and `zii,rave-sp-watchdog`; optional `nvmem` cell `"wdt-timeout"` seeds timeout; `watchdog_set_restart_priority(..., 255)`.
- Risks/study notes: probe unconditionally starts the watchdog and depends on core keepalives; stop path only reconfigures device and does not clear `WDOG_HW_RUNNING`; restart path is split between reboot notifier and watchdog `restart` callback, so reasoning about reset timing needs both functions.

## `sources/bpf-next/drivers/watchdog/rc32434_wdt.c`
- Purpose/integration: older miscdevice-style watchdog for IDT RC32434 SoC, directly manipulating `struct integ` MMIO registers from `asm/mach-rc32434/integ.h` rather than using modern watchdog core registration.
- Key symbols/config: module params `timeout` and `nowayout`; timeout conversion macros depend on external `idt_cpu_freq`; `SET_BITS()` updates bitfields in `errcs`/`wtc`; `/dev/watchdog` interface implemented through custom `ioctl`, open/release, magic close.
- Risks/study notes: `rc32434_wdt_start()` calls `rc32434_wdt_set()` while holding `io_lock`, and `rc32434_wdt_set()` also takes `io_lock`, which is a visible self-deadlock risk on non-recursive spinlocks; timeout range is tied to CPU clock and 32-bit compare register width.

## `sources/bpf-next/drivers/watchdog/rdc321x_wdt.c`
- Purpose/integration: miscdevice watchdog for RDC321x, using a software timer to periodically re-arm a very short hardware watchdog via PCI config-space writes on the southbridge device supplied in platform data.
- Key symbols/config: global `ticks` budget counts down in `rdc321x_wdt_trigger()`; `struct rdc321x_wdt_pdata` provides `sb_pdev`; resource `"wdt-reg"` gives config register offset; `RDC_WDT_INTERVAL` is `HZ/10+1`.
- Risks/study notes: `stop()` intentionally returns `-EIO`, so disable requests report failure even though state is changed; timeout/user semantics are nonstandard because userspace only resets `ticks` while kernel timer does actual hardware pinging; heavy reliance on platform data and PCI config side effects.

## `sources/bpf-next/drivers/watchdog/realtek_otto_wdt.c`
- Purpose/integration: watchdog-core driver for Realtek Otto MIPS platforms, modelling hardware’s two-phase timeout as Linux timeout + pretimeout.
- Key symbols/config: `otto_wdt_determine_timeouts()` chooses prescaler and phase tick split under `PHASE1/PHASE2` field limits; clock comes from `devm_clk_get_enabled`; optional firmware property `realtek,reset-mode` selects SOC/CPU/software reset behavior; phase1 IRQ calls `watchdog_notify_pretimeout()`.
- Risks/study notes: pretimeout cannot be disabled, so driver forces minimum effective timeout behavior; actual programmed timeout/pretimeout are rounded to tick geometry and written back into `wdev`; restart path disables phase1 IRQ and busy-waits for reset.

## `sources/bpf-next/drivers/watchdog/renesas_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RWDT, with runtime PM and restart support, plus SoC blacklist logic for problematic R-Car Gen2 SMP revisions.
- Key symbols/config: write helper `rwdt_write()` adds mandatory magic values; timeout is implemented by loading `RWTCNT` from `65536 - ticks`; divider search in probe chooses `cks` from `clk_divs[]`; PM suspend/resume stops and restarts active watchdogs.
- Risks/study notes: driver mixes normal runtime-PM start/stop with an atomic restart path that manually enables the clock; timeout math is bounded by 16-bit counter and chosen divider; blacklist behavior depends on `soc_device_match()` and `setup_max_cpus`.

## `sources/bpf-next/drivers/watchdog/renesas_wwdt.c`
- Purpose/integration: watchdog-core wrapper for Renesas window watchdog that assumes firmware already configured the one-shot setup and Linux only adapts to discovered state.
- Key symbols/config: reads `WDTA0WDTE` and `WDTA0MD` to infer running state, overflow interval, closed-window size, and whether error/pretimeout IRQs are enabled; only operation implemented is `start()`, which writes `WDTA0RUN | WDTA0_KEY`.
- Risks/study notes: no stop/ping/set-timeout path because hardware is treated as preconfigured and one-time programmable; registration return value from `devm_watchdog_register_device()` is ignored in the visible code; timing fields are derived from firmware state, not reprogrammed by Linux.

## `sources/bpf-next/drivers/watchdog/retu_wdt.c`
- Purpose/integration: watchdog-core driver for Nokia Retu MFD where hardware cannot be disabled, so kernel may self-feed it using delayed work when userspace is not actively managing it.
- Key symbols/config: `retu_wdt_ping_enable()` writes max timer then schedules `ping_work` at half period; `start()` stops background feeding and programs requested timeout; `stop()` re-enables background feeding instead of truly disabling hardware.
- Risks/study notes: semantics of “stop” are virtual rather than hardware-real; `nowayout` controls whether fallback self-feeding is ever started after probe; useful to study as a pattern for non-disablable watchdogs wrapped to fit watchdog core expectations.

## `sources/bpf-next/drivers/watchdog/riowd.c`
- Purpose/integration: miscdevice driver for Sun RIO watchdog implemented through a NatSemi Super I/O indexed register pair mapped from OF resources.
- Key symbols/config: only active register is `WDTO_INDEX` at index `0x05`, storing timeout in minutes; `riowd_writereg()` serializes index/data writes with a spinlock; `WDIOC_SETTIMEOUT` converts seconds to rounded-up minutes.
- Risks/study notes: singleton global `riowd_device` means only one instance is supported; driver uses legacy `of_ioremap/of_iounmap`; write path returns `1` on any nonzero write count rather than `count`, reflecting older misc watchdog conventions.

## `sources/bpf-next/drivers/watchdog/rn5t618_wdt.c`
- Purpose/integration: watchdog-core driver for the RN5T618 PMIC, using regmap operations on the parent MFD device.
- Key symbols/config: `rn5t618_wdt_map[]` maps four hardware timeout encodings to 1/8/32/128 seconds; `start()` enables repower-on, watchdog, and watchdog interrupt; `ping()` relies on watchdog-register read/write side effect and clears pending IRQ status.
- Risks/study notes: requested timeout is rounded up to the next supported discrete bucket; bootstatus is inferred from `RN5T618_POFFHIS` power-off history, with `VINDET` taking precedence over watchdog reset flag.

## `sources/bpf-next/drivers/watchdog/rt2880_wdt.c`
- Purpose/integration: watchdog-core driver for Ralink/MediaTek timer block using timer1 in watchdog mode.
- Key symbols/config: timeout is `w->timeout * freq`, where `freq = clk_rate / 65536`; boot cause comes from SoC reset-status register `SYSC_RSTSTAT`; optional reset controller is deasserted at probe.
- Risks/study notes: max timeout is bounded by a 16-bit load register (`0xffff / freq`); stop path pings before clearing enable; driver assumes timer1 ownership and direct access to SoC-specific `rt_sysc_r32()` helpers.

## `sources/bpf-next/drivers/watchdog/rtd119x_wdt.c`
- Purpose/integration: simple watchdog-core driver for Realtek RTD129x/RTD119x style hardware using clock-scaled overflow count and explicit enable/disable keys.
- Key symbols/config: `TCWCR` low byte carries enable magic (`0xff` enable, `0xa5` disable); `set_timeout()` writes `seconds * clk_rate` into overflow register `TCWOV`; probe clears/presets timer and registers a builtin platform driver.
- Risks/study notes: `watchdog_info.options` is `0`, so capabilities are intentionally minimal; `ping()` both clears and re-enables, which matters if hardware requires re-arming after reload; builtin registration means this is expected early/always-available on matching platforms.

## `sources/bpf-next/drivers/watchdog/rti_wdt.c`
- Purpose/integration: watchdog-core driver for TI K3 RTI watchdog, with runtime PM and optional reserved-memory bootstatus handoff.
- Key symbols/config: preload is `(timeout * freq) >> 13` capped by `WDT_PRELOAD_MAX`; hardware is always windowed, so `min_hw_heartbeat_ms` is derived from open-window size plus `MAX_HW_ERROR`; reserved memory containing sentinel words marks previous watchdog reset.
- Risks/study notes: if hardware is already running, probe reconstructs heartbeat, window size, and last keepalive; no stop op is exposed, effectively nowayout; bootstatus depends on a DT reserved-memory region of at least 12 bytes and is cleared after read.

## `sources/bpf-next/drivers/watchdog/rza_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RZ/A series with two hardware variants distinguished by 3-bit vs 4-bit clock-select behavior from OF match data.
- Key symbols/config: magic write protocol for `WTCSR/WTCNT/WRCSR`; `rza_wdt_calc_timeout()` precomputes counter start value `priv->count`; 3-bit variant exposes `max_hw_heartbeat_ms` because total timeout can be sub-second, 4-bit variant exposes second-based `max_timeout`.
- Risks/study notes: `set_timeout()` restarts the watchdog immediately; restart path hardcodes fastest settings and waits ~20us for reset; timeout computation differs materially between variants, so match data is central to understanding behavior.

## `sources/bpf-next/drivers/watchdog/rzg2l_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RZ/G2L and RZ/V2M families, combining runtime PM, reset control, and SoC-specific restart behavior.
- Key symbols/config: writes are synchronized to watchdog/peripheral clocks via computed nanosecond delay; timeout programming stores half-time because reset needs two consecutive overflow cycles; RZ/G2L restart forces a parity error via `PECR/PEEN`, while RZ/V2M restart uses reset + zero-timeout watchdog overflow.
- Risks/study notes: active timeout changes perform stop/start because `WDTSET` can only be updated after module reset; suspend/resume hooks stop and restart only active watchdogs; correct delay math depends on both `oscclk` and `pclk`.

## `sources/bpf-next/drivers/watchdog/rzn1_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RZ/N1 where hardware timeout is extremely short and write-once, so Linux relies on watchdog core heartbeats over a fixed hardware period.
- Key symbols/config: only register is `RZN1_WDT_RETRIGGER`; start writes enable/prescale/reset-mode bits plus reload value once; IRQ handler uses `emergency_restart()` on watchdog warning interrupt.
- Risks/study notes: once started, timeout cannot be changed and clock-rate changes after start would skew the interval; driver sets `WATCHDOG_NOWAYOUT_INIT_STATUS` and caps `max_hw_heartbeat_ms` to 1s, making core-assisted keepalive essential.

## `sources/bpf-next/drivers/watchdog/rzv2h_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RZ/V2H(P) and RZ/T2H, parameterized by per-SoC clock source/divider/reset-debug register capabilities.
- Key symbols/config: `struct rzv2h_of_data` drives count source, min/max clock-divider settings, timeout cycle count, and presence of separate `WDTDCR`; start programs full-window operation, restart reprograms minimum-time narrow window for rapid reset.
- Risks/study notes: restart has two branches depending on whether watchdog is already active because `WDTCR/WDTRCR` become one-shot after first refresh; timeout is effectively fixed by match-data maximum hardware heartbeat, with no custom `set_timeout` op implemented.

## `sources/bpf-next/drivers/watchdog/s32g_wdt.c`
- Purpose/integration: watchdog-core driver for NXP S32G SWT block with optional early enable at probe and support for reading remaining time by briefly disabling the watchdog.
- Key symbols/config: module params `timeout_param`, `nowayout`, `early_enable`; ping uses fixed service sequence `0xA602/0xB480`; `s32g_wdt_init()` sets debug-freeze enabled and stop-mode disabled.
- Risks/study notes: `get_timeleft()` temporarily stops and restarts hardware because counter output is only readable when disabled; `watchdog_info.options` unusually includes ioctl constants `WDIOC_GETTIMEOUT/GETTIMELEFT` rather than only `WDIOF_*` flags.

## `sources/bpf-next/drivers/watchdog/s3c2410_wdt.c`
- Purpose/integration: large multi-SoC Samsung/Exynos/Google watchdog-core driver handling diverse PMU sideband requirements, optional interrupt mode, cpufreq-sensitive timeout programming, suspend/resume, and restart.
- Key symbols/config: `struct s3c2410_wdt_variant` encodes PMU offsets/quirks such as reset masking, reset-status bit, debug-ack masking, counter-enable bit, and 32-bit counter support; `s3c2410wdt_set_heartbeat()` computes prescaler/divisor from source clock; cluster-specific variants are chosen via `samsung,cluster-index`.
- Risks/study notes: integration depends heavily on external syscon regmap and SoC quirks; `soft_noboot` switches from reset mode to interrupt-then-keepalive mode; good study target for how one driver spans many incompatible watchdog/PMU revisions without separate source files.

## `sources/bpf-next/drivers/watchdog/sa1100_wdt.c`
- Purpose/integration: legacy miscdevice watchdog built on SA11x0/PXA OS timer channel 3 rather than a dedicated watchdog IP block.
- Key symbols/config: open programs `OSMR3`, clears `OSSR_M3`, enables watchdog match in `OWER` and interrupt in `OIER`; timeout is stored as `pre_margin = oscr_freq * seconds`; `boot_status` comes from platform data.
- Risks/study notes: hardware cannot be disabled once opened, and release explicitly warns; global `reg_base`/`clk` mean single-instance assumptions; ioctl timeout validation guards against 32-bit match overflow.

## `sources/bpf-next/drivers/watchdog/sama5d4_wdt.c`
- Purpose/integration: watchdog-core driver for Atmel/Microchip watchdogs spanning classic SAMA5D4 style and SAM9X60/SAMA7G5 variants, with optional software-reset IRQ mode.
- Key symbols/config: `mr` and `ir` cache mode/interrupt configuration; writes to `WDT_CR`/`WDT_MR` are delayed by `WDT_DELAY` after each ping because hardware forbids rapid successive writes; DT properties `atmel,watchdog-type`, `atmel,idle-halt`, `atmel,dbg-halt` shape behavior.
- Risks/study notes: timeout updates on non-SAM9X60 require watchdog enabled because datasheet forbids editing `WDD/WDV` while disabled; resume path reinitializes MR and comments note that this implicitly pings the watchdog, which may be semantically undesirable.

## `sources/bpf-next/drivers/watchdog/sb_wdog.c`
- Purpose/integration: legacy miscdevice watchdog for SiByte SB1 using the second of two hardware watchdogs, with optional reuse of the first watchdog for kernel purposes via shared IRQ behavior.
- Key symbols/config: watchdog count is 23-bit microseconds; `sbwdog_set()` writes initial count, `sbwdog_pet()` sets reload bit; reboot notifier disables both kernel and user watchdogs on `SYS_DOWN/HALT`; IRQ handler either warns userspace watchdog or auto-pets kernel watchdog.
- Risks/study notes: hardcoded IO/IRQ addresses come from SoC headers, not discovery; timeout max is only about 8.3s; direct `__raw_*` accesses and global addresses make this highly platform-specific and non-portable.

## `sources/bpf-next/drivers/watchdog/sbc60xxwdt.c`
- Purpose/integration: miscdevice watchdog for SBC60xx boards where kernel-side timer pings a 1-second hardware watchdog, while userspace only refreshes a software heartbeat deadline.
- Key symbols/config: module params `wdt_start`, `wdt_stop`, `timeout`, `nowayout`; `wdt_timer_ping()` reads from `wdt_start` port every `HZ/4+1` while `next_heartbeat` has not expired; reboot notifier disables watchdog on shutdown.
- Risks/study notes: because hardware is refreshed in-kernel, watchdog effectiveness depends on both timer scheduling and userspace heartbeat policy; stop port `0x45` may already be reserved by system timer and is specially handled.

## `sources/bpf-next/drivers/watchdog/sbc7240_wdt.c`
- Purpose/integration: miscdevice watchdog for IEI NANO7240/SBC7240 using simple enable/disable/set-timeout I/O ports and bitflag-based open/close state.
- Key symbols/config: `wdt_status` tracks open/enabled/expect-close bits; `wdt_set_timeout()` writes timeout directly to `SBC7240_SET_TIMEOUT_PORT`; magic close uses `'V'`; reboot notifier disables on shutdown.
- Risks/study notes: disable port `0x043` is used without requesting the region because system timer already owns it; only 1..255 second timeouts are valid; driver has no bootstatus support.

## `sources/bpf-next/drivers/watchdog/sbc8360.c`
- Purpose/integration: miscdevice watchdog for SBC8360 boards using a two-step enable handshake and a table-driven mapping from timeout index to hardware base/multiplier registers.
- Key symbols/config: `wd_times[64][2]` is the core hardware abstraction; `sbc8360_activate()` writes `0x0A`, `0x0B`, multiplier, then waits for first ping to start countdown; module param `timeout` is an index, not seconds.
- Risks/study notes: timeout UX is nonstandard because users choose a table index; code uses blocking `msleep_interruptible()` between programming steps, reflecting hardware sequencing constraints; no ioctl interface is provided, only open/write/close semantics.

## `sources/bpf-next/drivers/watchdog/sbc_epx_c3.c`
- Purpose/integration: minimal miscdevice watchdog for WinSystems EPX-C3 using two fixed I/O ports for enable/disable and pet.
- Key symbols/config: `EPXC3_WATCHDOG_CTL_REG` and `EPXC3_WATCHDOG_PET_REG`; only one-second timeout is exposed (`WATCHDOG_TIMEOUT 1`); ioctl supports enable/disable/keepalive/gettimeout.
- Risks/study notes: no probing exists, so module must only be used on known hardware; open state is tracked by a plain integer `epx_c3_alive` without atomic bitops; no magic close, stop depends only on `nowayout`.

## `sources/bpf-next/drivers/watchdog/sbc_fitpc2_wdt.c`
- Purpose/integration: miscdevice watchdog for CompuLab SBC-FITPC2, gated by DMI board name and controlled through a command/data port protocol.
- Key symbols/config: `wdt_send_data()` sequences writes with long sleeps; `margin` must be 31..255 seconds; `wdt_enable()` turns interface on then programs reboot timeout; magic-close state is tracked with `wdt_status` bits under a mutex.
- Risks/study notes: every keepalive re-sends full interface enable + timeout programming, so ping cost is high; module only loads when `DMI_BOARD_NAME` contains `"SBC-FITPC2"`; write path returns `0` when `nowayout` is set and input length is nonzero, which is unusual.

## `sources/bpf-next/drivers/watchdog/sbsa_gwdt.c`
- Purpose/integration: watchdog-core driver for ARM SBSA generic watchdog, supporting both single-stage reset mode and two-stage panic-then-reset mode via module param `action`.
- Key symbols/config: control and refresh frames are separate MMIO resources; WOR register width depends on architecture version (`v0` 32-bit, `v1` 48-bit); `sbsa_gwdt_get_version()` also detects a MediaTek implementation needing the WS0-race workaround.
- Risks/study notes: visible comments explain a real keepalive race when `action=0`; in single-stage mode effective timeout is `2 * WOR`, so driver halves programmed WOR and doubles max heartbeat; bootstatus comes from `WCS_WS1`, and suspend/resume explicitly stop/start active hardware.

## `sources/bpf-next/drivers/watchdog/sc1200wdt.c`
- Purpose/integration: miscdevice watchdog for National Semiconductor PC87307/PC97307 power-management block, optionally via ISA PnP.
- Key symbols/config: indirect PM index/data registers `PMIR/PMDR`; `WDTO` stores timeout in minutes, `WDCF` configures which external IRQ activity also asserts WDO; `sc1200wdt_probe()` heuristically checks `PMC3` low nibble for `0x0e`.
- Risks/study notes: timeout API is seconds but hardware granularity is minutes; driver supports both manually supplied `io` and PnP-discovered I/O ports; probe heuristic can fail if certain peripherals are disabled, as the comment warns.

## `sources/bpf-next/drivers/watchdog/sc520_wdt.c`
- Purpose/integration: miscdevice watchdog for AMD Elan SC520 using memory-mapped control register and a kernel timer to keep a short hardware timeout alive.
- Key symbols/config: hardware must be unlocked with a fixed write sequence before config changes; driver programs `WDT_EXP_SEL_04` (~2s) and refreshes every `HZ/4+1`; userspace heartbeat only updates `next_heartbeat`.
- Risks/study notes: timer-driven design means hardware timeout is decoupled from userspace timeout parameter; direct `ioremap()` of fixed `MMCR_BASE + OFFS_WDTMRCTL` assumes platform default mapping; stop is possible unless `nowayout`.

## `sources/bpf-next/drivers/watchdog/sch311x_wdt.c`
- Purpose/integration: miscdevice watchdog for SMSC SCH311x Super-I/O chips, discovered by scanning common Super-I/O config ports and then exposed through a synthetic platform device/driver pair.
- Key symbols/config: `sch311x_detect()` checks device IDs `0x7c/0x7d/0x7f`, selects logical device `0x0a`, and records runtime register base; timeout can be seconds or rounded-up minutes depending on magnitude; watchdog is enabled by repurposing `GP60` pins for WDT function.
- Risks/study notes: global singleton state and runtime-port reservations mean only one device is supported; bootstatus is derived from `WDT_CTRL` status bit; driver bypasses watchdog core entirely and retains legacy miscdevice semantics.
