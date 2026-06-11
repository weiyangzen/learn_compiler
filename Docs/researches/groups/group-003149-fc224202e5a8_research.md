## `sources/bpf-next/drivers/rtc/rtc-sa1100.c`
- Purpose/integration: platform RTC driver for SA11x0/PXA2xx-style MMIO RTC blocks; wires time/alarm handling into the Linux RTC class and exports `sa1100_rtc_init()` for reuse.
- Key symbols/deps: `sa1100_rtc_interrupt()` clears/acks quirky `RTSR` bits, `sa1100_rtc_probe()` selects register layout by SoC/DT compatibility, `sa1100_rtc_ops` provides time/alarm/proc hooks; depends on `clk`, `platform_device`, MMIO helpers, IRQ APIs, RTC core, OF/PM.
- Risks/study notes: hardware has documented RTSR spurious-pending behavior and nonuniform register offsets; alarm programming rewrites `RTSR` with multiple read-modify-write cycles under spinlock, so this file is mainly about errata containment and correct interrupt acknowledgement.

## `sources/bpf-next/drivers/rtc/rtc-sa1100.h`
- Purpose/integration: shared private header defining `struct sa1100_rtc` state and exposing `sa1100_rtc_init()` for the companion driver.
- Key symbols/deps: stores lock, MMIO register pointers (`rcnr`, `rtar`, `rtsr`, `rttr`), IRQ numbers, `rtc_device *`, and `clk *`; depends only on kernel core types.
- Risks/study notes: no abstraction beyond raw pointers, so register layout correctness is entirely determined by probe-time setup in the `.c` file.

## `sources/bpf-next/drivers/rtc/rtc-sc27xx.c`
- Purpose/integration: Spreadtrum SC27xx RTC driver over parent regmap, supporting wall clock, “normal” power-on alarm, and auxiliary deep-sleep-only alarm.
- Key symbols/deps: `sprd_rtc_get_secs()/set_secs()` translate split sec/min/hour/day registers to `time64_t`; `sprd_rtc_lock_alarm()` programs SPG lock state and poweroff flag; `sprd_rtc_set_alarm()` selects normal vs auxiliary alarm based on RTC core `aie_timer`; depends on `regmap`, threaded IRQs, OF, RTC core.
- Risks/study notes: behavior depends on always-on vs non-always-on register groups and long update latencies (~125 ms), so polling/flag clearing is correctness-critical; the `valid` flag derives from power-status semantics, not from RTC core validation.

## `sources/bpf-next/drivers/rtc/rtc-sd2405al.c`
- Purpose/integration: simple I2C/regmap RTC driver for SD2405AL, exposing only read/set time.
- Key symbols/deps: `sd2405al_enable_reg_write()/disable_reg_write()` implement ordered write-unlock sequences; time registers are bulk-read/written in BCD with 12h/24h decoding; probe configures range 2000-2099 and registers as an I2C RTC.
- Risks/study notes: register-write enable/disable ordering is mandatory; `set_time` exits early on intermediate errors and does not guarantee relocking on failure, so error paths are worth reviewing.

## `sources/bpf-next/drivers/rtc/rtc-sd3078.c`
- Purpose/integration: I2C/regmap RTC driver for SD3078 with basic time read/write support.
- Key symbols/deps: `sd3078_enable_reg_write()` unlocks protected registers; time is stored as BCD and hours can be read in 12h or 24h mode, while writes force 24h mode; probe enables write access and registers the RTC for years 2000-2099.
- Risks/study notes: `WRITE_PROTECT_EN` is compiled as `0`, so disable/reenable write protection is dead code in normal builds; probe permanently enables write access, which is a policy choice rather than strict protection.

## `sources/bpf-next/drivers/rtc/rtc-sh.c`
- Purpose/integration: SuperH/RZ/A on-chip RTC platform driver with time, alarm, wakeup, and legacy capability variations.
- Key symbols/deps: `sh_rtc_read_time()` uses carry-flag and subsecond retry logic for coherent snapshots, `sh_rtc_set_time()` handles 2-digit vs 4-digit year capability, `sh_rtc_set_alarm()` supports per-field “don’t care” alarm matching via `AR_ENB`; depends on MMIO, clocks, IRQs, RTC core, optional `asm/rtc.h`.
- Risks/study notes: year handling and register width differ by capability bits, and coherent reads rely on retry loops around hardware carry behavior; `clk_enable/disable` are used without managed prepare in the fast path, reflecting older clock API style.

## `sources/bpf-next/drivers/rtc/rtc-snvs.c`
- Purpose/integration: Freescale/NXP SNVS low-power RTC driver using a regmap/syscon-backed secure counter plus alarm/wakeup support.
- Key symbols/deps: `rtc_read_lp_counter()` stabilizes 64-bit counter reads and converts 47-bit ticks to seconds, `rtc_write_sync_lp()` waits for low-power domain synchronization, `snvs_rtc_enable()` toggles `SRTC_ENV`; depends on regmap, syscon phandle fallback MMIO, clocks, wake IRQ support, RTC core.
- Risks/study notes: clock enable/disable balancing is spread across normal ops, IRQ handling, probe, and noirq PM hooks; `snvs_rtc_set_time()` returns early on disable failure without disabling the clock, so error-path resource symmetry deserves scrutiny.

## `sources/bpf-next/drivers/rtc/rtc-spacemit-p1.c`
- Purpose/integration: minimal PMIC child RTC driver for SpacemiT P1 using parent regmap and no alarm/update features.
- Key symbols/deps: `p1_rtc_read_time()` retries until two identical second reads because the documented latch is unreliable; `p1_rtc_set_time()` disables `RTC_EN` while bulk-writing six raw time bytes; probe clears unsupported RTC feature bits and bounds range to 2000-2063.
- Risks/study notes: hardware encoding is nonstandard (`tm_mday - 1`, `tm_year - 100`) and comments note a hardware bug around unstable snapshots; no validation beyond RTC core assumptions is present.

## `sources/bpf-next/drivers/rtc/rtc-spear.c`
- Purpose/integration: ST SPEAr MMIO RTC driver with BCD-packed date/time/alarm registers and wake-capable alarm IRQ.
- Key symbols/deps: `rtc_wait_not_busy()` and `is_write_complete()` mediate register write completion via status bits, `tm2bcd()/bcd2tm()` convert in-place, `spear_rtc_enable_interrupt()/disable_interrupt()` manage alarm IRQ mask; depends on clock, platform MMIO, IRQ, PM sleep.
- Risks/study notes: in-place `tm2bcd()` mutates caller-provided `rtc_time`, which is acceptable here but easy to misuse mentally; suspend/resume behavior diverges depending on wakeup capability and manually toggles clock/interrupt state.

## `sources/bpf-next/drivers/rtc/rtc-ssd202d.c`
- Purpose/integration: SigmaStar/MStar SSD202D RTC driver for an unusual isolated register interface where reads/writes require `iso_en` gating sequences.
- Key symbols/deps: `ssd202d_rtc_isoctrl()` emits a fixed handshake sequence and polls ack bits, `ssd202d_rtc_read_reg()/write_reg()` shuttle data through `RDDATA/WRDATA`, and time is modeled as `base + counter`; depends on MMIO, polling helpers, RTC core.
- Risks/study notes: all correctness hinges on the handshake sequence and timing assumptions; helper functions ignore return status from `ssd202d_rtc_isoctrl()`, so failures do not propagate cleanly.

## `sources/bpf-next/drivers/rtc/rtc-st-lpc.c`
- Purpose/integration: ST LPC-backed RTC driver where the low-power timer acts as both clock source and alarm source.
- Key symbols/deps: `st_rtc_read_time()/set_time()` convert between counter ticks and seconds using `clkrate`, `st_rtc_set_hw_alarm()` programs alarm registers under WDT gate, `rtc->alarm` caches the last programmed alarm in software; depends on DT `st,lpc-mode`, clock, MMIO, IRQ, wake support.
- Risks/study notes: alarm scheduling is relative (`alarm_secs -= now_secs`) and cached state is software-owned, so hardware and software can diverge after resets/resume; `range_max` is derived from `U64_MAX / clkrate`, effectively exposing huge ranges.

## `sources/bpf-next/drivers/rtc/rtc-starfire.c`
- Purpose/integration: built-in RTC reader for Starfire systems using OpenBoot PROM evaluation rather than local hardware registers.
- Key symbols/deps: `starfire_get_time()` constructs an OBP Forth command string and asks firmware for `unix-gettod`; only `.read_time` is exposed.
- Risks/study notes: no set-time/alarm support and complete dependence on firmware behavior; this is a thin compatibility shim rather than a normal hardware driver.

## `sources/bpf-next/drivers/rtc/rtc-stk17ta8.c`
- Purpose/integration: Simtek STK17TA8 RTC/NVRAM platform driver with optional alarm IRQ and RTC-backed NVMEM region.
- Key symbols/deps: `stk17ta8_rtc_read_time()/set_time()` use `RTC_READ/RTC_WRITE` flags around BCD registers including a separate century byte; `stk17ta8_rtc_update_alarm()` programs masked alarm bytes and interrupt enable; `devm_rtc_nvmem_register()` exposes battery-backed RAM before the RTC register window.
- Risks/study notes: continuous-read mitigation is a crude `msleep(1)` when the same jiffy repeats; alarm behavior multiplexes update and alarm events through wildcard seconds alarm bytes, so understanding `irqen` and `RTC_UF` interactions matters.

## `sources/bpf-next/drivers/rtc/rtc-stm32.c`
- Purpose/integration: full-featured STM32 RTC driver family with SoC-specific register layouts, alarm IRQs, backup-domain coordination, optional LSCO/alarm pinctrl exposure, and RIF access checks on newer parts.
- Key symbols/deps: `stm32_rtc_data` tables describe per-SoC register offsets/quirks; `stm32_rtc_init()` computes prescalers from `rtc_ck`; WPR unlock/lock plus `enter_init_mode()/wait_sync()` gate safe calendar writes; custom pinctrl/pinmux actions expose LSCO and alarm-out; depends on clocks, syscon/regmap, wake IRQ, pinctrl, RTC core.
- Risks/study notes: this file carries the most policy and hardware variation in the set; alarm validity is intentionally limited to “upcoming month” because hardware lacks full month/year matching, and secure/RIF configuration can make the device inaccessible at probe time.

## `sources/bpf-next/drivers/rtc/rtc-stmp3xxx.c`
- Purpose/integration: Freescale STMP3xxx/MMIO RTC driver with alarm support and optional child watchdog registration.
- Key symbols/deps: `stmp3xxx_wait_time()` waits until the seconds register is not marked stale, alarm enable toggles both persistent wake bits and IRQ mask bits, and optional `stmp3xxx_wdt_register()` spawns a watchdog child using RTC-domain accessors; depends on `stmp_reset_block`, SoC-specific SET/CLR register semantics, OF, IRQ, RTC core.
- Risks/study notes: reset policy is conditional on watchdog state, and suspend/resume forcibly reset the block then clear alarm-persistent bits; crystal source selection is partly fuse-driven and partly DT-overridable, which affects low-power behavior.

## `sources/bpf-next/drivers/rtc/rtc-sun4v.c`
- Purpose/integration: built-in SUN4V hypervisor RTC exposing host TOD read/write services to Linux.
- Key symbols/deps: `hypervisor_get_time()` and `hypervisor_set_time()` retry on `HV_EWOULDBLOCK` with bounded `udelay()` loops and map other failures to warnings/errors; RTC ops are only time read/set.
- Risks/study notes: behavior is entirely hypervisor-mediated, with no alarm or local state; on timeout or unsupported operations the driver degrades to warning plus zero/negative error returns.

## `sources/bpf-next/drivers/rtc/rtc-sun6i.c`
- Purpose/integration: Allwinner A31/A23/H3/H6/etc. RTC driver plus early clock-provider initialization for LOSC/internal oscillator/gated outputs; also exposes GP battery-backed data as NVMEM.
- Key symbols/deps: `sun6i_rtc_clk_init()` registers clocks via `CLK_OF_DECLARE_DRIVER`, `sun6i_rtc_gettime()/settime()` support either YMD+HMS or newer linear-day encoding, `sun6i_rtc_setalarm()` uses either absolute wall-clock alarm registers or relative counter semantics depending on SoC flag; depends on clock framework, optional RTC CCU, OF, IRQ, NVMEM, PM.
- Risks/study notes: global static `sun6i_rtc` couples clock-init and later platform-driver probe, which is unusual; alarm semantics and `range_max` differ materially for `RTC_LINEAR_DAY` SoCs, so compatibility data is central.

## `sources/bpf-next/drivers/rtc/rtc-sunplus.c`
- Purpose/integration: Sunplus SP7021 RTC driver with MMIO time/alarm registers, wake IRQ, and optional battery trickle charger programming from DT.
- Key symbols/deps: `sp_rtc_alarm_irq_enable()` writes combined mask/data words into `RTC_CTRL`, `sp_rtc_set_trickle_charger()` interprets `trickle-resistor-ohms` and `aux-voltage-chargeable` DT properties, probe manages clock/reset and keeps RTC alive across system reset; depends on clock, reset controller, IRQ, OF.
- Risks/study notes: `sp_rtc_set_trickle_charger(struct device dev)` takes `struct device` by value rather than pointer, which is atypical and worth double-checking; alarm enable is inferred from whether `RTC_ALARM_SET` is zero, not from a separate hardware status bit.

## `sources/bpf-next/drivers/rtc/rtc-sunxi.c`
- Purpose/integration: older Allwinner A10/A20 RTC driver with relative-countdown alarm programming and SoC-specific year field width/leap-bit layout.
- Key symbols/deps: `sunxi_rtc_data_year` compatibility data defines min/max year, mask, and leap-bit position; `sunxi_rtc_setalarm()` converts absolute target time to day/hour/min/sec delta encoded in `SUNXI_ALRM_DHMS`; depends on MMIO, IRQ, OF, RTC core.
- Risks/study notes: supported year range is hardware-limited and enforced explicitly; alarm programming only supports up to 255 days ahead and relies on current date registers for readback context.

## `sources/bpf-next/drivers/rtc/rtc-tegra.c`
- Purpose/integration: Tegra internal RTC driver with shadowed time reads, single alarm channel use, and suspend-time wake configuration.
- Key symbols/deps: `tegra_rtc_wait_while_busy()` aligns writes around the periodic AHB copy window, `tegra_rtc_read_time()` reads milliseconds first to latch shadow seconds, `tegra_rtc_irq_handler()` clears mask/status and reports alarm or periodic events; depends on MMIO, optional DT clock, IRQ, PM sleep.
- Risks/study notes: comments describe tight hardware timing assumptions, but the first loop in `tegra_rtc_wait_while_busy()` appears inverted relative to the surrounding explanation, so that helper merits close validation; suspend directly rewrites interrupt mask/status to leave only wake-capable alarm0.

## `sources/bpf-next/drivers/rtc/rtc-test.c`
- Purpose/integration: synthetic platform RTC test driver that instantiates three in-kernel devices, one without alarm support and two with timer-based alarms.
- Key symbols/deps: `rtc_test_data` stores a software `offset` from real time plus a `timer_list` alarm, `test_rtc_set_alarm()` maps RTC alarm times to jiffies, and `test_init()` allocates/adds multiple platform devices under one driver.
- Risks/study notes: purely software emulation, so it is useful for RTC core behavior rather than hardware quirks; alarm expiration is clamped to `U32_MAX` jiffies and uses real-time offset arithmetic, which can skew long alarms.

## `sources/bpf-next/drivers/rtc/rtc-ti-k3.c`
- Purpose/integration: TI K3 RTC driver using regmap fields, 48-bit second counters, alarm IRQs, calibration via RTC offset API, and scratch registers exposed through NVMEM.
- Key symbols/deps: `k3rtc_configure()` handles lock/unlock, erratum-aware boot assumptions, 32 kHz sync mode, and IRQ cleanup; `k3rtc_fence()` is the core cross-domain synchronization primitive; `read_offset/set_offset` map ppb offsets to hardware compensation register units; depends on regmap-field, clocks (`osc32k`, `vbus`), SoC identification, threaded IRQs.
- Risks/study notes: this driver is dominated by hardware-domain synchronization and TI erratum i2327 handling; correctness depends on respecting 32 kHz fence timing and on bootloader behavior for affected SoCs.

## `sources/bpf-next/drivers/rtc/rtc-tps6586x.c`
- Purpose/integration: TI TPS6586x PMIC RTC child driver using parent MFD register accessors, with basic time/alarm support.
- Key symbols/deps: RTC counts in 1 kHz ticks, so `read_time/set_time` shift seconds by 10 bits; `set_alarm()` programs only a 14-bit-second-range alarm window and clamps too-far alarms by forcing an already-expired value; depends on `tps6586x_*` MFD helpers, threaded IRQs, PM sleep.
- Risks/study notes: alarm horizon is very limited (`0x3FFF` seconds) and the “too far” fallback intentionally causes nonfuture programming; start time is anchored to 2009 and `set_start_time` is enabled, which affects RTC core interpretation.

## `sources/bpf-next/drivers/rtc/rtc-tps65910.c`
- Purpose/integration: TPS65910 PMIC RTC driver with BCD time/alarm registers, interrupt support, and crystal compensation exposed through RTC offset APIs.
- Key symbols/deps: `tps65910_rtc_read_time()` first latches live counters via `GET_TIME`, `set_time()` stops/restarts RTC around bulk writes, `tps65910_rtc_set_calibration()/get_calibration()` map two-byte compensation registers to signed calibration and then to ppb in `read_offset/set_offset`; depends on parent `tps65910` regmap/MFD, threaded IRQs, PM sleep.
- Risks/study notes: compensation math swaps sign to match RTC offset API semantics and rejects prohibited/out-of-range values; alarm availability is conditional on IRQ acquisition, otherwise the driver clears the RTC alarm feature bit.
