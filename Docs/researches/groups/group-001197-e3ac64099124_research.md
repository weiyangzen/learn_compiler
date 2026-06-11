## `sources/bpf-next/drivers/clocksource/ingenic-sysost.c`
- Purpose: early timer driver for Ingenic XBurst SYSOST, exposing two derived clocks from the OST block plus a per-CPU one-shot clockevent and a 32-bit free-running clocksource/sched_clock.
- Important symbols: `struct ingenic_ost`, `struct ingenic_ost_clk`, `ingenic_ost_probe()`, `ingenic_ost_global_timer_init()`, `ingenic_ost_percpu_timer_init()`, `ingenic_ost_cevt_set_next()`, `ingenic_ost_global_timer_read_cntl()`. Clock divider control comes from `OSTCCR_PRESCALE1_MASK`/`OSTCCR_PRESCALE2_MASK`; channel enables use `OSTESR_*`/`OSTECR_*`.
- Dependencies/configuration: relies on OF timer declaration (`TIMER_OF_DECLARE`), OF clock provider registration, IRQ 0 for the per-CPU timer, and `dt-bindings/clock/ingenic,sysost.h` channel IDs. Uses a single `"ost"` parent clock plus exported child clocks `"percpu timer"` and `"global timer"`.
- Integration role: `ingenic_ost_probe()` maps MMIO, enables the OST block clock, registers two clock-provider outputs, then `ingenic_ost_init()` wires channel 2 as clocksource and channel 1 as clockevent before registering `sched_clock`.
- Risks: global singleton `ingenic_ost` means one active instance; cleanup is asymmetric after init failures; `of_irq_get()` checks `!timer_virq` rather than `< 0`; the clocksource only reads `OST2CNTL`, so visible width is 32-bit.
- Study notes: rate selection is discrete (`/1`, `/4`, `/16`) via `ingenic_ost_get_prescale()`. Clockevent programming clears flags, reloads `OST1DFR`, clears channel 1, enables it, then unmasks compare interrupt.

## `sources/bpf-next/drivers/clocksource/ingenic-timer.c`
- Purpose: Ingenic TCU timer driver that uses one TCU channel as a 16-bit clocksource and allocates one one-shot clockevent channel per CPU.
- Important symbols: `struct ingenic_tcu`, `struct ingenic_tcu_timer`, `ingenic_tcu_clocksource_init()`, `ingenic_tcu_setup_cevt()`, `ingenic_tcu_cevt_cb()`, `ingenic_per_cpu_event_handler()`. Channel assignment is driven by `pwm_channels_mask`.
- Dependencies/configuration: depends on `linux/mfd/ingenic-tcu.h` register macros, device-tree compatibles for several SoCs, a regmap from the device node, and hotplug via `cpuhp_setup_state()`. Clock IDs come from `dt-bindings/clock/ingenic,tcu.h`.
- Integration role: `ingenic_tcu_init()` clears `OF_POPULATED`, validates a PWM-reservation mask, assigns free channels to each possible CPU and one more to the clocksource, registers the clocksource, then starts per-CPU clockevents when CPUs come online. A later platform probe only attaches drvdata for PM.
- Risks: hard limit of `0xffff` in `ingenic_tcu_cevt_set_next()` reflects 16-bit hardware; channel allocation assumes enough non-PWM channels exist; interrupt handling is deferred to target CPUs with `smp_call_function_single_async()`, which adds complexity.
- Study notes: the clocksource channel is reset, loaded with `0xffff`, started, and read directly from `TCNT`; the event path uses `TDFR`, zeroes `TCNT`, and enables the channel. Suspend/resume only gates clocks, not full reprogramming.

## `sources/bpf-next/drivers/clocksource/jcore-pit.c`
- Purpose: per-CPU PIT driver for J-Core SoCs, with a nanosecond-based global clocksource/sched_clock and one per-CPU clockevent instance.
- Important symbols: `struct jcore_pit`, `jcore_sched_clock_read()`, `jcore_pit_set()`, `jcore_pit_local_init()`, `jcore_timer_interrupt()`, `jcore_pit_init()`. `enable_val` encodes enable bit, priority, and hardware IRQ selection.
- Dependencies/configuration: OF-mapped MMIO per CPU, a percpu IRQ requested with `request_percpu_irq()`, and CPU hotplug callbacks via `cpuhp_setup_state()`. `clocksource_mmio_init()` is used for the global clocksource.
- Integration role: one shared base provides `REG_SECLO`/`REG_NSEC` timekeeping, while each present CPU gets its own mapped PIT instance for local events. The driver programs interrupt routing based on the mapped hardware IRQ number.
- Risks: per-CPU MMIO mapping failures are logged and skipped rather than aborting; the scheduling clock is assembled from `SECLO` and `NSEC`, so consistency depends on the retry loop; comments note hardware differences between AIC1 and AIC2 routing.
- Study notes: periodic mode reuses `periodic_delta`; one-shot mode disables the PIT in the IRQ handler. The driver treats the PIT as a clocksource in real nanoseconds rather than raw cycles.

## `sources/bpf-next/drivers/clocksource/mips-gic-timer.c`
- Purpose: MIPS GIC timer support providing a clocksource, per-CPU one-shot clockevents, and optionally sched_clock when frequency stability guarantees hold.
- Important symbols: `gic_read_count_*()`, `gic_next_event()`, `gic_compare_interrupt()`, `gic_clockevent_init()`, `__gic_clocksource_init()`, `gic_clocksource_of_init()`, `gic_clocksource_unstable()`.
- Dependencies/configuration: depends on MIPS CPS/CM/GIC helpers from `asm/mips-cps.h`, DT clock + IRQ, percpu IRQs, CPU hotplug, and an optional clk notifier for rate changes.
- Integration role: DT init validates presence of a GIC parent, acquires a reference clock or `clock-frequency`, registers a GIC-backed clocksource, then installs per-CPU compare interrupts as one-shot clockevents. For multicluster systems it switches to redirected counter reads and disables VDSO GIC mode.
- Risks: stability is conditional; a post-rate-change notifier can mark the clocksource unstable. Ratings are adjusted heuristically based on `gic_frequency` and CPU-frequency support. Cross-CPU event programming uses remote VP compare registers and can return `-ETIME`.
- Study notes: counter width is derived from `GIC_CONFIG_COUNTBITS`; 64-bit capable hardware uses direct 64-bit reads, otherwise double-sampled 2x32-bit reads. `sched_clock_register()` is deliberately gated by stability and single-cluster constraints.

## `sources/bpf-next/drivers/clocksource/mmio.c`
- Purpose: generic helper for simple MMIO-backed clocksources.
- Important symbols: `struct clocksource_mmio`, `clocksource_mmio_readl_up()`, `clocksource_mmio_readl_down()`, `clocksource_mmio_readw_up()`, `clocksource_mmio_readw_down()`, `clocksource_mmio_init()`.
- Dependencies/configuration: thin wrapper around `clocksource_register_hz()` plus relaxed MMIO reads; callers provide register base, width, frequency, rating, and the read helper matching counter direction/width.
- Integration role: many platform timer drivers in this set use it to avoid open-coding a `struct clocksource` for simple 16/32-bit up/down counters.
- Risks: no unregister/free path is shown; `clocksource_mmio_init()` allocates state permanently. Valid bit width is constrained to 16..64.
- Study notes: down-counters are normalized by bitwise inversion and masking so callers present a monotonically increasing logical clock.

## `sources/bpf-next/drivers/clocksource/mps2-timer.c`
- Purpose: ARM MPS2 timer support, splitting one instance into a 32-bit down-counting clocksource/sched_clock and another into a periodic/oneshot clockevent.
- Important symbols: `struct clockevent_mps2`, `mps2_sched_read()`, `mps2_timer_set_next_event()`, `mps2_timer_set_periodic()`, `mps2_timer_interrupt()`, `mps2_clocksource_init()`, `mps2_clockevent_init()`.
- Dependencies/configuration: accepts either `clock-frequency` or a DT clock, uses OF IRQ parsing, `clocksource_mmio_init()` with `clocksource_mmio_readl_down()`, and `TIMER_OF_DECLARE`.
- Integration role: `mps2_timer_init()` opportunistically initializes one probed node as the clocksource and another as the clockevent using static `has_clocksource`/`has_clockevent` guards.
- Risks: first-success-wins behavior means probe order matters; each init path maps MMIO and enables a clock but does not show shared-instance coordination beyond the static flags.
- Study notes: the clocksource path disables the timer, loads/reloads `0xffffffff`, enables free-running mode, then publishes both clocksource and sched_clock. The clockevent path keeps a software `clock_count_per_tick` for periodic mode.

## `sources/bpf-next/drivers/clocksource/mxs_timer.c`
- Purpose: Freescale MXS TIMROT timer driver using one hardware timer for clockevents and another for the clocksource; v1 hardware exposes only 16 bits, v2 exposes 32 bits.
- Important symbols: `timrot_is_v1()`, `timrotv1_get_cycles()`, `timrotv1_set_next_event()`, `timrotv2_set_next_event()`, `mxs_clocksource_init()`, `mxs_clockevent_init()`, `mxs_timer_init()`.
- Dependencies/configuration: OF MMIO/IRQ/clock, STMP reset helpers, `clocksource_mmio_init()` for v2, and version detection from different version-register offsets for MX23 vs MX28.
- Integration role: init resets the block, reads version, programs timer 0 as event source and timer 1 as free-running source, then registers IRQ-backed one-shot clockevents and a continuous clocksource.
- Risks: v1/v2 behavior diverges materially; v1 clocksource width is only 16 bits and uses a custom read function, while v2 also installs `sched_clock`. Error cleanup is minimal after partial init.
- Study notes: both event and source timers are configured as decrementing timers; logical time is produced by bitwise inversion. Timer source selection differs between v1 (`32KHZ_XTAL`) and v2 (`TICK_ALWAYS`).

## `sources/bpf-next/drivers/clocksource/nomadik-mtu.c`
- Purpose: Nomadik/UX500 Multi-Timer Unit driver providing a 32-bit down-counting clocksource on timer 0 and a periodic/oneshot clockevent on timer 1.
- Important symbols: `read_CRTR()`, `nmdk_clkevt_next()`, `nmdk_clksrc_reset()`, `nmdk_clkevt_reset()`, `nmdk_timer_interrupt()`, `nmdk_timer_init()`.
- Dependencies/configuration: uses two named clocks (`apb_pclk`, `timclk`), OF MMIO + IRQ, and `clocksource_mmio_init(...readl_down)`. Also registers a `delay_timer`.
- Integration role: init enables clocks, chooses a prescaler (`/1` or `/16`) based on source frequency, programs timer 0 as continuous clocksource, then installs timer 1 as the kernel event source.
- Risks: shared globals (`mtu_base`, `clk_prescale`, `nmdk_cycle`) make this effectively singleton-only; periodic and oneshot behavior share state through `clkevt_periodic`; `nmdk_clkevt_next()` ignores its `ev` parameter.
- Study notes: `last_crtr`-style accumulation is not needed here because the clocksource is a plain 32-bit free-running counter. The minimum clockevent delta is raised when the rate is low.

## `sources/bpf-next/drivers/clocksource/numachip.c`
- Purpose: Numachip2-specific x86 timer implementation using LCSR timer registers for a 64-bit clocksource and per-CPU one-shot clockevents.
- Important symbols: `numachip2_timer_read()`, `numachip2_set_next_event()`, `numachip_timer_interrupt()`, `numachip_timer_each()`, `numachip_timer_init()`.
- Dependencies/configuration: depends entirely on Numachip/x86 platform helpers (`numachip2_read64_lcsr`, `x86_platform_ipi_callback`, `schedule_on_each_cpu`), with no DT/OF path.
- Integration role: only activates when `numachip_system == 2`; registers a 1 GHz-equivalent (`NSEC_PER_SEC`) clocksource and sets up per-CPU deadline-style clockevents via platform IPIs.
- Risks: tight platform coupling; frequency is hard-coded through `mult=1`, `shift=0`, and `clocksource_register_hz(..., NSEC_PER_SEC)`, so correctness depends on hardware time units matching nanoseconds.
- Study notes: the event device template is copied into each per-CPU instance, then `clockevents_register_device()` is called from `schedule_on_each_cpu()` after programming local interrupt routing.

## `sources/bpf-next/drivers/clocksource/renesas-ostm.c`
- Purpose: Renesas OSTM driver that uses the first discovered channel as free-running clocksource/sched_clock and subsequent channels as interrupt-driven clockevents.
- Important symbols: `ostm_timer_stop()`, `ostm_init_clksrc()`, `ostm_init_sched_clock()`, `ostm_clock_event_next()`, `ostm_set_periodic()`, `ostm_init_clkevt()`, `ostm_init()`.
- Dependencies/configuration: built on the `timer-of` helper layer plus optional reset control. Uses `clocksource_mmio_init(...readl_up)` and a later platform-driver probe path that re-enters the same init logic.
- Integration role: `system_clock` being `NULL` decides whether a probed channel becomes the clocksource or a clockevent. Additional channels get IRQ-backed periodic/oneshot event devices.
- Risks: singleton `system_clock` makes first-probe order semantically important; the driver calls `ostm_init()` from both `TIMER_OF_DECLARE` and a builtin platform driver, so understanding population flags matters.
- Study notes: `OSTM_CTL` uses the same value for oneshot and freerun (`0x02`) in this file, but usage differs by whether `CMP` is zero/free-run or programmed for events.

## `sources/bpf-next/drivers/clocksource/samsung_pwm_timer.c`
- Purpose: common Samsung PWM-based timer backend choosing one PWM channel for a continuous clocksource/sched_clock and another for periodic/oneshot clockevents.
- Important symbols: `struct samsung_pwm_clocksource pwm`, `samsung_timer_set_prescale()`, `samsung_timer_set_divisor()`, `samsung_time_setup()`, `samsung_set_next_event()`, `samsung_clocksource_init()`, `_samsung_pwm_clocksource_init()`.
- Dependencies/configuration: depends on `clocksource/samsung_pwm.h` variant data, a global exported `samsung_pwm_lock`, OF or non-OF init paths, and a `"timers"` clock. Variant fields control bit width, divisor encoding, tint status register presence, and output-channel masking.
- Integration role: `_samsung_pwm_clocksource_init()` selects two non-output channels from the variant mask, initializes clock resources, registers the clockevent first, then registers the clocksource and sched_clock.
- Risks: heavy global singleton state prevents multiple independent instances; channel selection is greedy using `fls(mask)`, so DT output-mask correctness is critical; event code patches around a possible `cycles == 0` bug from the clockevents core.
- Study notes: source register addressing is special-cased for channel 4. Resume paths reapply prescaler/divisor and interrupt status setup for both source and event roles.

## `sources/bpf-next/drivers/clocksource/scx200_hrt.c`
- Purpose: module clocksource driver for the Geode SCx200 high-resolution timer, intended as a replacement when TSC is unreliable.
- Important symbols: module params `mhz27` and `ppm`, `read_hrt()`, `cs_hrt`, `init_hrt_clocksource()`.
- Dependencies/configuration: uses SCx200 configuration-block I/O ports from `linux/scx200.h`, reserves the timer I/O region, and programs the high-res timer config register directly.
- Integration role: on module init, enables the timer at either 1 MHz or 27 MHz, applies a ppm adjustment to the advertised rate, and registers a 32-bit continuous clocksource.
- Risks: module parameters directly affect declared frequency and therefore timekeeping correctness; no clockevent support or sched_clock support is present here.
- Study notes: the read path is just `inl()` of the timer value; all complexity is in selecting/configuring the oscillator source and correcting the nominal frequency.

## `sources/bpf-next/drivers/clocksource/sh_cmt.c`
- Purpose: large multi-flavor SuperH/R-Car CMT driver supporting 16/32/48-bit hardware variants, with channels usable as clockevents, clocksources, or both.
- Important symbols: `struct sh_cmt_info`, `struct sh_cmt_channel`, `sh_cmt_enable()/disable()`, `sh_cmt_clock_event_program_verify()`, `sh_cmt_interrupt()`, `sh_cmt_register_clocksource()`, `sh_cmt_register_clockevent()`, `sh_cmt_setup_channel()`.
- Dependencies/configuration: platform or OF data selects a `sh_cmt_info` model describing register width, accessors, channel masks, and overflow semantics. Uses runtime PM/genpd, early platform support, and per-channel IRQs.
- Integration role: `sh_cmt_setup()` maps registers, enables the functional clock, computes an effective count rate, allocates channels, then assigns the first channel to clockevents and the second (or only) channel to the clocksource.
- Risks: this file contains the most intricate reprogramming logic in the set. `FLAG_REPROGRAM`, `FLAG_SKIPEVENT`, wrap detection, and match verification exist to avoid missing events around counter races; correctness depends on subtle ordering and hardware delay assumptions.
- Study notes: single-channel mode multiplexes clocksource and clockevent on one counter and accumulates `total_cycles` in the IRQ path. R-Car Gen2 variants have per-channel start/stop registers and explicit channel clock-enable (`CMCLKE`) handling.

## `sources/bpf-next/drivers/clocksource/sh_mtu2.c`
- Purpose: SuperH MTU2 periodic clockevent driver using one or more MTU2 channels, without a clocksource implementation.
- Important symbols: `struct sh_mtu2_channel`, `sh_mtu2_enable()/disable()`, `sh_mtu2_interrupt()`, `sh_mtu2_clock_event_set_periodic()`, `sh_mtu2_setup_channel()`.
- Dependencies/configuration: platform/OF driver with runtime PM and early platform support; grabs `"fck"` and per-channel IRQs by name (`"tgi%ua"`). Register access is channel-relative with a shared `TSTR`.
- Integration role: `sh_mtu2_setup()` maps the block, counts IRQs up to the three known channel offsets, requests channel IRQs, and registers each usable channel as a periodic clockevent.
- Risks: no oneshot or clocksource support; channels lacking declared interrupts are silently skipped; timer programming is fixed to divide-by-64 and TGRA periodic compare mode.
- Study notes: the event path only acknowledges `TSR_TGFA` and calls the handler. Power management is handled via runtime PM/syscore wrappers around enable/disable.

## `sources/bpf-next/drivers/clocksource/sh_tmu.c`
- Purpose: SuperH TMU driver supporting both clockevents and clocksources across classic SH and SH3 register layouts.
- Important symbols: `enum sh_tmu_model`, `struct sh_tmu_channel`, `sh_tmu_enable()/disable()`, `sh_tmu_set_next()`, `sh_tmu_clocksource_read()`, `sh_tmu_register_clockevent()`, `sh_tmu_register_clocksource()`.
- Dependencies/configuration: platform or OF data provides model/channel count; uses runtime PM/genpd, shared `TSTR`, and `"fck"` clock. First channel becomes clockevent, second becomes clocksource.
- Integration role: `sh_tmu_setup()` enables the clock long enough to determine `rate = clk_get_rate()/4`, maps registers, allocates channels, and registers each selected role.
- Risks: clocksource and clockevent can share enable state through `enable_count`, so suspend/resume and role transitions must preserve reference counting; only one clocksource channel is registered even if more exist.
- Study notes: the hardware is a down-counter; clocksource reads `TCNT ^ 0xffffffff` to produce an increasing value. Periodic events reload `TCOR`, oneshot events leave `TCOR` at `0xffffffff`.

## `sources/bpf-next/drivers/clocksource/timer-armada-370-xp.c`
- Purpose: Marvell Armada 370/375/XP timer driver using global timer 0 as clocksource/sched_clock and a local timer 0 per CPU as periodic/oneshot clockevent.
- Important symbols: `armada_370_xp_clkevt_next_event()`, `armada_370_xp_timer_starting_cpu()`, `armada_370_xp_timer_common_init()`, `armada_370_xp_read_sched_clock()`, `armada_370_xp_timer_syscore_ops`.
- Dependencies/configuration: two MMIO ranges from DT (global + local), a fixed or divided functional clock depending on SoC, percpu IRQ, CPU hotplug, `clocksource_mmio_init(...readl_down)`, and syscore suspend/resume save/restore.
- Integration role: SoC-specific init functions choose the correct clock source and whether the 25 MHz fixed-timer mode is usable, then delegate to the common init that registers the clocksource, sched_clock, delay timer, and per-CPU clockevents.
- Risks: semantics differ between Armada 370/375/XP; when no fixed clock exists the driver uses the coherency-fabric clock divided by `TIMER_DIVIDER`, which is explicitly less stable for cpufreq-sensitive systems.
- Study notes: local timer interrupts are acknowledged through `LCL_TIMER_EVENTS_STATUS`; global clocksource uses an always-reloading down-counter. The syscore hooks only preserve timer 0 control state.

## `sources/bpf-next/drivers/clocksource/timer-atmel-pit.c`
- Purpose: AT91 PIT driver combining a periodic clockevent with a synthetic clocksource built from the PIT interval counter and current interval value.
- Important symbols: `struct pit_data`, `read_pit_clk()`, `pit_clkevt_set_periodic()`, `at91sam926x_pit_reset()`, `at91sam926x_pit_interrupt()`, `at91sam926x_pit_dt_init()`.
- Dependencies/configuration: OF MMIO/IRQ/clock, PIT master clock divided by 16, and a shared IRQ handler. No oneshot support is exposed here.
- Integration role: init computes `cycle = pit_rate / HZ`, resets and starts the PIT, registers a composite clocksource whose width depends on `PICNT` plus `ilog2(cycle)`, then installs a periodic clockevent on the same hardware.
- Risks: clocksource quality depends on interrupt-driven accumulation in `data->cnt`; without clockevent interrupts, effective width is limited. The IRQ is shared and the handler explicitly checks that periodic mode is active.
- Study notes: `PIIR` is used for non-destructive clocksource reads, `PIVR` is used in the IRQ path to acknowledge elapsed intervals. Suspend/resume stop and then fully reset the PIT.

## `sources/bpf-next/drivers/clocksource/timer-atmel-st.c`
- Purpose: AT91 system-timer driver using the 32 kHz slow-clock counter as both clocksource and periodic/oneshot clockevent source.
- Important symbols: `read_CRTR()`, `at91rm9200_timer_interrupt()`, `clkevt32k_set_oneshot()`, `clkevt32k_set_periodic()`, `clkevt32k_next_event()`, `atmel_st_timer_init()`.
- Dependencies/configuration: syscon/regmap access to the ST block, one shared IRQ, and a slow clock from DT. The counter width is fixed at 20 bits (`AT91_ST_CRTV`/`AT91_ST_ALMV` implied by headers).
- Integration role: init disables and flushes all timer interrupts, requests the shared IRQ, enables the slow clock, sets `RTMR` prescaler to 1, then registers both the clockevent and a 32 kHz clocksource.
- Risks: `CRTR` is documented as asynchronously updated and potentially non-monotonic, hence the double-read stabilization loop; oneshot mode is implemented through an absolute alarm register and relies on a minimum delta of 2 ticks to avoid wrap races.
- Study notes: periodic handling compensates delayed ticks by looping while `crtr - last_crtr >= timer_latch`. Alarm and periodic interrupts share the same handler and are discriminated by status bits.

## `sources/bpf-next/drivers/clocksource/timer-atmel-tcb.c`
- Purpose: AT91 TCB-based timer framework combining either one 32-bit channel or two chained 16-bit channels into a 32-bit clocksource, plus channel 2 as periodic/oneshot clockevent.
- Important symbols: `tc_get_cycles()`, `tc_get_cycles32()`, `tc_clksrc_suspend()/resume()`, `setup_clkevents()`, `tcb_setup_dual_chan()`, `tcb_setup_single_chan()`, `tcb_clksrc_init()`.
- Dependencies/configuration: depends on `soc/at91/atmel_tcb.h`, multiple named clocks (`t0_clk`, `t1_clk`, `t2_clk`, `slow_clk`), OF match data describing counter width and optional generic clock support, and syscore ops for suspend/resume of the free-running source.
- Integration role: DT init is guarded by singleton `tcaddr`; it picks a divisor giving at least ~5 MHz when possible, programs channel 0/1 as the clocksource, registers sched_clock and delay timer, then optionally programs channel 2 as clockevent.
- Risks: clocksource shape differs sharply between 16-bit and 32-bit TCB hardware; suspend/resume restores raw channel state from cached registers, so outside users of the same TCB block would be fragile. IRQ fallback from channel 2 to channel 0 reflects DT compatibility hazards.
- Study notes: dual-channel mode uses TIOA0 overflow to clock channel 1, yielding a 32-bit composite counter. Clockevent rate is slow-clock based on 16-bit hardware but derived from the selected divisor on 32-bit hardware.

## `sources/bpf-next/drivers/clocksource/timer-cadence-ttc.c`
- Purpose: Cadence TTC driver using timer 1 as clocksource/sched_clock and timer 2 as periodic/oneshot clockevent.
- Important symbols: `struct ttc_timer`, `struct ttc_timer_clocksource`, `struct ttc_timer_clockevent`, `ttc_set_interval()`, `__ttc_clocksource_read()`, `ttc_setup_clocksource()`, `ttc_setup_clockevent()`, `ttc_rate_change_clocksource_cb()`.
- Dependencies/configuration: platform driver for `cdns,ttc`, two adjacent timer sub-blocks in one TTC, separate input clocks chosen via each timer’s clock-source bit, and clk notifiers to handle frequency changes.
- Integration role: first successful platform probe initializes once via static `initialized`. Clocksource setup enables prescaling and starts an incrementing free-run counter; clockevent setup configures interval mode, IRQs, and clockevent registration.
- Risks: clocksource prescaler must track clock-rate changes exactly; notifier code only accepts near power-of-two scaling with small absolute error (`MAX_F_ERR`). Global static `ttc_sched_clock_val_reg` and `initialized` make this singleton-only.
- Study notes: both source and event divide by a fixed `PRESCALE` of 2048 here. The clocksource notifier may rewrite the prescaler before or after a rate change depending on scale-up vs scale-down direction.

## `sources/bpf-next/drivers/clocksource/timer-clint.c`
- Purpose: RISC-V CLINT driver providing a 64-bit MMIO clocksource/sched_clock, per-CPU one-shot timer events, and SMP IPIs through the same block.
- Important symbols: `clint_get_cycles64()`, `clint_rdtime()`, `clint_clock_next_event()`, `clint_timer_interrupt()`, `clint_timer_starting_cpu()`, `clint_ipi_interrupt()`, `clint_timer_init_dt()`.
- Dependencies/configuration: DT MMIO + IRQs for `RV_IRQ_TIMER` and `RV_IRQ_SOFT`, percpu IRQs, CPU hotplug, RISC-V CSR manipulation (`IE_TIE`), and optional IPI mux setup on SMP.
- Integration role: init validates that the described interrupts are timer/soft IRQs, maps the CLINT, registers the 64-bit clocksource and sched_clock, requests percpu timer IRQs, optionally wires chained IPI handling, then enables per-CPU clockevents on CPU start.
- Risks: 32-bit builds rely on stable lo/hi rereads for `mtime`; interrupt mapping must resolve both timer and soft IRQ domains or init aborts. The driver assumes `riscv_timebase` as the authoritative frequency.
- Study notes: next-event programming writes `mtimecmp` for the current hart and reenables timer interrupts in `CSR_IE`. In M-mode builds it also exports the public `clint_time_val` pointer.

## `sources/bpf-next/drivers/clocksource/timer-cs5535.c`
- Purpose: AMD Geode CS5535/CS5536 MFGPT clockevent-only driver using one MFGPT timer fed from the 32.768 kHz source.
- Important symbols: `disable_timer()`, `start_timer()`, `mfgpt_set_periodic()`, `mfgpt_next_event()`, `mfgpt_tick()`, `cs5535_mfgpt_init()`.
- Dependencies/configuration: module-based init, CS5535 MFGPT allocation/setup helpers, optional module parameter for IRQ selection, and a fixed divisor/scale choice (`MFGPT_DIVISOR 16`, `MFGPT_HZ 2048`).
- Integration role: allocates any working-domain MFGPT, binds CMP2 to an IRQ, requests that IRQ, programs scale/event mode, and registers a periodic/oneshot clockevent.
- Risks: no clocksource role; the interrupt handler manually checks setup bits to filter shared IRQs. Timing range and resolution are constrained by the chosen fixed 32 kHz source and divisor.
- Study notes: periodic mode is implemented by leaving CMP2 enabled after clearing the event, while oneshot mode restarts per request. Maximum programmable interval is effectively 16-bit.

## `sources/bpf-next/drivers/clocksource/timer-davinci.c`
- Purpose: TI DaVinci timer backend using TIM34 as a periodic clocksource and TIM12 as a one-shot clockevent, with a special single-half mode when TIM34 is reserved.
- Important symbols: `struct davinci_clockevent`, `davinci_clocksource`, `davinci_clockevent_set_next_event_std()`, `davinci_clockevent_set_next_event_cmp()`, `davinci_clocksource_init_tim34()`, `davinci_clocksource_init_tim12()`, `davinci_timer_register()`.
- Dependencies/configuration: external `struct davinci_timer_cfg` from `clocksource/timer-davinci.h`, a prepared functional clock, reserved memory region, IRQ resources, and optional compare-register support via `cmp_off`.
- Integration role: `davinci_timer_register()` is the main entry point; it maps the block, resets it, creates one clockevent device on TIM12, sets up a 32-bit clocksource/sched_clock on TIM34 or TIM12, and registers the IRQ-backed event source.
- Risks: behavior depends on whether `cmp_off` is nonzero; in compare mode TIM12 doubles as both clockevent and clocksource, otherwise TIM12/TIM34 are split. Resource ownership is manual (`request_mem_region`, `ioremap`, `request_irq`).
- Study notes: TIM12 standard mode programs `PRD12` and oneshot enable, while compare mode writes an absolute future compare value relative to current TIM12. The clocksource always uses a 32-bit register and exposes `CLOCKSOURCE_MASK(32)`.

## `sources/bpf-next/drivers/clocksource/timer-digicolor.c`
- Purpose: Conexant Digicolor timer driver using Timer B as a 32-bit down-counting clocksource/sched_clock and Timer C as the periodic/oneshot clockevent.
- Important symbols: `struct digicolor_timer`, `dc_timer_disable()/enable()`, `digicolor_clkevt_set_periodic()`, `digicolor_clkevt_next_event()`, `digicolor_timer_sched_read()`, `digicolor_timer_init()`.
- Dependencies/configuration: OF MMIO, one clock, and timer-specific IRQ selection by timer index rather than a single IRQ 0. Uses `clocksource_mmio_init(...readl_down)`.
- Integration role: init maps the shared timer/watchdog registers, enables Timer B as a free-running source, registers sched_clock and clocksource, then attaches Timer C as the event timer.
- Risks: shared register block with the watchdog means the mapping is intentionally non-exclusive; fixed timer choices are hard-coded (`Timer A` reserved, `B` source, `C` events).
- Study notes: event programming is direct count-load plus mode select; the IRQ handler simply forwards to the clockevent layer and does not explicitly acknowledge anything in this file.

## `sources/bpf-next/drivers/clocksource/timer-econet-en751221.c`
- Purpose: EcoNet EN751221 timer driver providing a shared 32-bit MMIO clocksource and one per-CPU one-shot clockevent per hardware timer.
- Important symbols: `reg_ctl()/reg_compare()/reg_count()`, `cevt_is_pending()`, `cevt_set_next_event()`, `cevt_init_cpu()`, `sched_clock_read()`, `timer_init()`.
- Dependencies/configuration: OF MMIO with one block per two CPUs, a DT clock for frequency, a percpu IRQ, and CPU hotplug. The visible hardware model is two compare/count pairs per control block.
- Integration role: `timer_init()` maps enough blocks for `num_possible_cpus()`, registers clocksource and sched_clock from timer 0, then `cevt_init()` requests a percpu IRQ and prepares one `clock_event_device` per possible CPU.
- Risks: new code date is 2025 and cleanup paths are sparse; blocks are sized by `NR_CPUS`/`num_possible_cpus()`, so topology assumptions matter. `cevt_set_next_event()` only does a simple late-programming check against half the minimum delta.
- Study notes: pending-state detection comes from control-register high bits. The IRQ handler clears an event by writing the current count back into the compare register.

## `sources/bpf-next/drivers/clocksource/timer-ep93xx.c`
- Purpose: EP93xx timer driver using 40-bit timer 4 as clocksource/sched_clock and 32-bit timer 3 as a one-shot clockevent.
- Important symbols: `struct ep93xx_tcu`, `ep93xx_clocksource_read()`, `ep93xx_clkevt_set_next_event()`, `ep93xx_clkevt_shutdown()`, `ep93xx_timer_interrupt()`, `ep93xx_timer_of_init()`.
- Dependencies/configuration: OF MMIO + IRQ, `lo_hi_readq()` style access to the 40-bit free-running timer, and `clocksource_mmio_init()` with a custom read callback.
- Integration role: init maps the block, enables timer-4 high-word latching, registers the 40-bit clocksource and sched_clock, then requests the timer-3 IRQ and registers a one-shot clockevent at `EP93XX_TIMER123_RATE`.
- Risks: clockevent name is `"timer1"` even though the code uses timer 3; correctness depends on timer-4 high-byte capture semantics. No periodic mode is implemented.
- Study notes: timer 3 is programmed by clearing control, writing the next load, and re-enabling in periodic-mode bit configuration. Clocksource rate constants are hard-coded in the file.

## `sources/bpf-next/drivers/clocksource/timer-fsl-ftm.c`
- Purpose: Freescale FlexTimer Module driver using one FTM instance as a 16-bit clocksource/sched_clock and another as a periodic/oneshot clockevent.
- Important symbols: `struct ftm_clock_device`, `ftm_counter_enable()/disable()`, `ftm_set_next_event()`, `ftm_evt_interrupt()`, `ftm_clocksource_init()`, `ftm_clockevent_init()`, `ftm_calc_closest_round_cyc()`.
- Dependencies/configuration: OF MMIO for separate source/event bases, one IRQ, two clock pairs named `ftm-evt-counter-en`/`ftm-evt` and `ftm-src-counter-en`/`ftm-src`, and optional big-endian register access.
- Integration role: init maps both bases, resolves clocks, picks the smallest prescaler that keeps `periodic_cyc` within 16 bits, registers the source and event roles, then enables the counters.
- Risks: global `priv` singleton; maximum clockevent delta is only `0xffff`; `ftm_set_next_event()` assumes disabling the counter is enough to latch `MOD`. Source and event use separate bases but share global config state.
- Study notes: the clocksource path sets `CNTIN=0`, `MOD=~0`, resets the counter, then registers `sched_clock` and a 16-bit `clocksource_mmio` up-counter. Clockevent periodic mode is implemented on top of the oneshot path by reusing `periodic_cyc`.

## `sources/bpf-next/drivers/clocksource/timer-fttmr010.c`
- Purpose: Faraday/Gemini/Moxart/ASPEED timer driver using timer 2 as free-running clocksource/sched_clock and timer 1 as periodic/oneshot clockevent.
- Important symbols: `struct fttmr010`, `fttmr010_timer_set_next_event()`, `fttmr010_timer_set_periodic()`, `fttmr010_timer_shutdown()`, `ast2600_timer_shutdown()`, `fttmr010_common_init()`.
- Dependencies/configuration: OF clock `"PCLK"`, MMIO, one IRQ, and SoC-specific control-register layouts for classic vs ASPEED vs AST2600 variants. Registers for interrupt state/mask exist only on non-ASPEED variants.
- Integration role: common init maps the block, selects the right timer-1 enable bits, starts timer 2 as a free-running clocksource, registers sched_clock and a `clocksource_mmio`, then attaches timer 1 as the event source.
- Risks: count direction differs by variant; ASPEED uses down-counting and different enable bits, while non-ASPEED uses count-up plus match/overflow interrupts. AST2600 has a special clear register and separate IRQ-ack path.
- Study notes: `local_fttmr` is a fast singleton for sched_clock/delay reads. The clocksource read helper choice (`readl_up` vs `readl_down`) is selected at init based on variant behavior.

## `sources/bpf-next/drivers/clocksource/timer-goldfish.c`
- Purpose: Goldfish virtual timer driver providing a 64-bit clocksource and a one-shot alarm-based clockevent.
- Important symbols: `struct goldfish_timer`, `goldfish_timer_read()`, `goldfish_timer_set_oneshot()`, `goldfish_timer_next_event()`, `goldfish_timer_irq()`, `goldfish_timer_init()`.
- Dependencies/configuration: depends on Goldfish register definitions from `clocksource/timer-goldfish.h` and `linux/goldfish.h`, plus a provided MMIO base and IRQ from outside this file.
- Integration role: allocates a per-device structure, reserves the MMIO resource, registers a 64-bit clocksource at 1 GHz (`NSEC_PER_SEC`), requests the IRQ, and registers a one-shot clockevent.
- Risks: no DT/platform discovery here; caller must provide base + IRQ correctly. Clocksource flags are `0` rather than explicitly continuous. Error paths leak some earlier allocations/resource reservations.
- Study notes: the timer exposes current time through separate low/high registers, where reading low latches high. Alarm programming writes a 64-bit absolute deadline split into high/low halves.

## `sources/bpf-next/drivers/clocksource/timer-gx6605s.c`
- Purpose: GX6605S timer-of driver using one timer half as oneshot clockevent and another fixed-offset half as up-counting clocksource/sched_clock.
- Important symbols: `gx6605s_timer_interrupt()`, `gx6605s_timer_set_oneshot()`, `gx6605s_timer_set_next_event()`, `gx6605s_clkevt_init()`, `gx6605s_clksrc_init()`, static `struct timer_of to`.
- Dependencies/configuration: built on `timer-of`, with base/IRQ/clock acquired through helper flags. The clocksource sits at `CLKSRC_OFFSET` relative to the event timer block.
- Integration role: `gx6605s_timer_init()` initializes the timer-of state, configures the first timer as a dynamic-IRQ oneshot clockevent, then configures the second as a 32-bit count-up clocksource and sched_clock.
- Risks: event timeout is implemented by loading `ULONG_MAX - delta` because hardware interrupts on overflow, so correctness depends on that counter model. The clocksource and event halves are assumed identical except for fixed offsets.
- Study notes: the event handler clears status and zeroes `TIMER_INI` before invoking the handler. Clocksource init explicitly resets, enables, and starts the source timer with zero divider and zero initial value.
