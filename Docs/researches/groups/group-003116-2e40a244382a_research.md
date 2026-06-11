## `sources/bpf-next/drivers/pwm/pwm-fsl-ftm.c`
- Purpose: Freescale/NXP FlexTimer Module PWM driver using `regmap` and the generic PWM core; supports SoC variants with shared period across channels.
- Important symbols/config: `struct fsl_ftm_soc` describes quirks (`has_enable_bits`, `has_flt_reg`, `npwm`); `struct fsl_pwm_periodcfg` caches the chosen clock source/prescaler/MOD; `fsl_pwm_apply_config()` enforces one hardware period for all active channels; DT matches `fsl,vf610-ftm-pwm`, `fsl,imx8qm-ftm-pwm`, `nxp,s32g2-ftm-pwm`.
- Dependencies/integration: depends on `linux/fsl/ftm.h` register definitions, four clocks (`ftm_sys`, `ftm_fix`, `ftm_ext`, `ftm_cnt_clk_en`, optional `ipg`), `regcache` for suspend/resume, and the platform PWM framework.
- Risks/study notes: period changes are blocked with `-EBUSY` if other PWMs are active; write protection handling around FTM registers is central; suspend code disables clocks per requested/enabled PWM and assumes cached register restore is sufficient.

## `sources/bpf-next/drivers/pwm/pwm-gpio.c`
- Purpose: pure software PWM over one GPIO using an `hrtimer`; exposes a single atomic PWM channel.
- Important symbols/config: `struct pwm_gpio` holds current/next `pwm_state`, `running/changing/level`, and a spinlock; `pwm_gpio_round()` snaps period/duty down to `hrtimer_resolution`; `pwm_gpio_timer()` applies deferred updates only at period boundaries.
- Dependencies/integration: uses non-sleeping GPIOs only (`gpiod_cansleep()` rejected), `hrtimer`, firmware node GPIO lookup, and `pwm_chip.atomic = true`.
- Risks/study notes: very short pulses below timer resolution are rejected; state changes while running are intentionally delayed until the output goes low; CPU/timer jitter is inherent because this is not hardware PWM.

## `sources/bpf-next/drivers/pwm/pwm-hibvt.c`
- Purpose: HiSilicon BVT PWM controller driver with per-channel period/duty registers and optional re-enable quirk after updates.
- Important symbols/config: `struct hibvt_pwm_soc` provides `num_pwms` and `quirk_force_enable`; `hibvt_pwm_config()` derives period/duty from clock rate in MHz; control bits live in `PWM_CTRL_ADDR(x)` with enable/polarity/keep flags.
- Dependencies/integration: platform MMIO + one clock + one reset control; DT compatibles select SoC-specific channel counts and quirk behavior.
- Risks/study notes: arithmetic is coarse because conversion uses MHz/kHz scaling; probe keeps the clock enabled for lifetime until remove; `quirk_force_enable` implies hardware latching problems on some variants.

## `sources/bpf-next/drivers/pwm/pwm-img.c`
- Purpose: Imagination Technologies PWM block driver with runtime PM and shared syscon interaction for PDM/PWM muxing.
- Important symbols/config: `img_pwm_config()` selects one of four divider modes and computes `timebase`/`duty`; `img_pwm_soc_data.max_timebase` constrains valid periods; only normal polarity is accepted.
- Dependencies/integration: requires MMIO registers, `sys_clk` and `pwm_clk`, a syscon regmap from `img,cr-periph`, runtime autosuspend, and sleep-state save/restore buffers in `struct img_pwm_chip`.
- Risks/study notes: `min_period_ns` is artificially bounded by `MIN_TMBASE_STEPS` for duty resolution; enable path also clears PDM bits in shared peripheral registers; suspend/resume manually snapshots channel/config registers outside regcache.

## `sources/bpf-next/drivers/pwm/pwm-imx-tpm.c`
- Purpose: i.MX TPM PWM driver for a timer block where period/counter are shared across channels.
- Important symbols/config: `pwm_imx_tpm_round_state()` computes prescaler, MOD, and CnV from requested state; `struct imx_tpm_pwm_chip` tracks `user_count`, `enable_count`, and `real_period`; channel enable/polarity come from `CnSC` `ELS/MSB/MSA` fields.
- Dependencies/integration: MMIO + one enabled clock + pinctrl sleep/default transitions; channel count is read dynamically from `PWM_IMX_TPM_PARAM`.
- Risks/study notes: shared-period restriction is enforced with `-EBUSY`; active polarity changes are refused; register update waits by polling until latched, so timeout/error behavior matters for debugging.

## `sources/bpf-next/drivers/pwm/pwm-imx1.c`
- Purpose: minimal i.MX1/i.MX21 PWM driver that mostly adjusts duty ratio against a preconfigured hardware period.
- Important symbols/config: only `MX1_PWMC`, `MX1_PWMS`, `MX1_PWMP` are used; `pwm_imx1_config()` reads the current period register and writes sample value `max - p`; only normal polarity is supported.
- Dependencies/integration: requires `ipg` and `per` clocks plus one MMIO resource; registers are touched only while clocks are enabled.
- Risks/study notes: period programming is intentionally incomplete and relies on boot firmware having already configured the block; suitable mostly for backlight-like consumers, not precise waveform generation.

## `sources/bpf-next/drivers/pwm/pwm-imx27.c`
- Purpose: fuller i.MX27+ PWM driver with readable state, prescaler computation, FIFO handling, and an erratum workaround.
- Important symbols/config: `pwm_imx27_apply()` calculates prescale/period/sample values, manages FIFO fullness, and handles `ERR051198`; `imx->duty_cycle` caches duty when hardware is disabled and unreadable.
- Dependencies/integration: bulk clock handling for `"ipg"` and `"per"`, MMIO access, single-channel PWM core integration.
- Risks/study notes: disabled output always goes low regardless of polarity; the erratum workaround uses IRQ disabling and carefully timed back-to-back SAR writes, which is the core complexity to study here.

## `sources/bpf-next/drivers/pwm/pwm-intel-lgm.c`
- Purpose: Intel LGM fan-controller PWM driver for fixed-period, 2-wire fan mode.
- Important symbols/config: fixed `LGM_PWM_PERIOD_2WIRE_NS`; `lgm_pwm_apply()` only scales duty into an 8-bit field and rejects inverted polarity or shorter-than-fixed periods; `lgm_pwm_init()` programs default RPM and 2-wire mode.
- Dependencies/integration: MMIO via `regmap`, one clock, one reset control, platform registration.
- Risks/study notes: behavior is intentionally narrow: no polarity switching, no variable period, disable forces inactive output; driver is best read as a fan-control shim rather than a generic PWM implementation.

## `sources/bpf-next/drivers/pwm/pwm-iqs620a.c`
- Purpose: PWM wrapper over the Azoteq IQS620A MFD block, exposing one fixed-period PWM output on GPIO3/LTX.
- Important symbols/config: fixed `IQS620_PWM_PERIOD_NS = 1 ms`; duty is represented as `duty_scale` in 1/256 ms units; `iqs620_pwm_notifier()` replays state after `IQS62X_EVENT_SYS_RESET`.
- Dependencies/integration: depends on parent `iqs62x_core`, its `regmap`, and notifier chain; uses a mutex because device reset and PWM API calls race on the same state.
- Risks/study notes: hardware cannot generate true 0% duty while enabled, so low duty values are modeled by disabling output; `get_state()` reports that compromise rather than raw register semantics.

## `sources/bpf-next/drivers/pwm/pwm-jz4740.c`
- Purpose: Ingenic JZ47xx/X1000 PWM driver built on TCU channels and per-channel clocks.
- Important symbols/config: `jz4740_pwm_can_use_chn()` defaults to channels 2+ unless firmware property overrides; `jz4740_pwm_apply()` rounds clock rate down to fit 16-bit period registers and uses `TCU_TCSR_PWM_INITL_HIGH` tricks to emulate polarity cleanly.
- Dependencies/integration: depends on parent TCU `regmap`, dynamically acquired `timer%u` clocks per requested PWM, and SoC data for channel count.
- Risks/study notes: correctness relies on `clk_round_rate()` rounding down, explicitly called out as an API assumption; disable path writes duty > period to restore init level on TCU2 channels.

## `sources/bpf-next/drivers/pwm/pwm-keembay.c`
- Purpose: Intel Keem Bay PWM driver for six channels with explicit high/low cycle counters.
- Important symbols/config: `KMB_PWM_HIGHLOW_OFFSET(ch)` stores 16-bit high and low counts; `keembay_pwm_apply()` converts ns to counts, rejects inverted polarity, and bounds both halves to `U16_MAX`.
- Dependencies/integration: MMIO registers plus one always-enabled clock acquired through devm action helpers.
- Risks/study notes: no protection against first-period mixed old/new output after duty changes; lead-in/repeat fields are hardwired to infinite-repeat, zero-leadin each apply.

## `sources/bpf-next/drivers/pwm/pwm-loongson.c`
- Purpose: Loongson PWM driver with OF and ACPI support for a simple duty/period/control register block.
- Important symbols/config: `pwm_loongson_config()` converts ns to 32-bit cycle counts using cached `clk_rate`; optional clock support falls back to `LOONGSON_PWM_FREQ_DEFAULT` for ACPI-only cases; `chip->atomic = true`.
- Dependencies/integration: one MMIO resource, optional enabled clock, ACPI ID `LOON0006`, suspend/resume hooks that require the PWM to be off.
- Risks/study notes: if clock rate is unavailable from hardware, all timings depend on the 50 MHz default; suspend rejects active PWM with `-EBUSY`.

## `sources/bpf-next/drivers/pwm/pwm-lp3943.c`
- Purpose: PWM front-end for the LP3943 LED/GPIO expander, mapping each of two hardware PWM generators onto configured output sets.
- Important symbols/config: `lp3943_pwm_request_map()` claims output pins via `pin_used`; `lp3943_pwm_config()` clamps period to the chip’s discrete 6.25 µs..1.6 ms range and scales duty to 8-bit; DT parser reads `ti,pwm0` / `ti,pwm1` output lists.
- Dependencies/integration: tightly coupled to parent `struct lp3943`, platform data or DT-provided output maps, and mux register helpers from the MFD.
- Risks/study notes: output ownership is the main correctness constraint; disabling sets outputs high because pins are open-drain, which matters for consumers expecting inactive-low semantics.

## `sources/bpf-next/drivers/pwm/pwm-lpc18xx-sct.c`
- Purpose: NXP LPC18xx SCT PWM driver using unified 32-bit timer mode, one reserved event for period, and one event per requested channel for duty.
- Important symbols/config: `event_map` tracks event allocation; `lpc18xx_pwm_config()` enforces global period sharing; `lpc18xx_pwm_enable()` programs event-triggered set/clear actions and conflict resolution for 100% duty.
- Dependencies/integration: one enabled `"pwm"` clock, MMIO registers, direct `pwmchip_add/remove`.
- Risks/study notes: max simultaneous outputs are effectively 15 because event 0 is reserved for period; period changes are only allowed when at most one channel is requested; understanding SCT event routing is key.

## `sources/bpf-next/drivers/pwm/pwm-lpc32xx.c`
- Purpose: simple LPC32xx single-channel PWM driver using a small control register with period divisor and duty encoding.
- Important symbols/config: `lpc32xx_pwm_config()` derives a 1..256 period divisor and a 1..255 inverted duty encoding; enable bit is `PWM_ENABLE`, disabled output level is forced low in probe.
- Dependencies/integration: MMIO + one clock + generic platform PWM registration.
- Risks/study notes: only normal polarity is supported; arithmetic is constrained by the fixed 8-bit divisor/duty fields, so out-of-range periods return `-ERANGE`.

## `sources/bpf-next/drivers/pwm/pwm-lpss-pci.c`
- Purpose: PCI transport wrapper for the shared Intel LPSS PWM core.
- Important symbols/config: `pwm_lpss_probe_pci()` enables the PCI device, maps BAR0, selects a `pwm_lpss_boardinfo` from PCI IDs, and delegates to `devm_pwm_lpss_probe()`.
- Dependencies/integration: depends entirely on `pwm-lpss.c` and exported boardinfo structs from the shared namespace `PWM_LPSS`; runtime PM is allowed after probe.
- Risks/study notes: all hardware behavior lives in the shared core; this file is only bus glue plus power-management entry/exit.

## `sources/bpf-next/drivers/pwm/pwm-lpss-platform.c`
- Purpose: ACPI/platform transport wrapper for Intel LPSS PWM.
- Important symbols/config: `pwm_lpss_probe_platform()` gets `pwm_lpss_boardinfo` from ACPI match data, maps MMIO, delegates to `devm_pwm_lpss_probe()`, and conditionally sets `DPM_FLAG_NO_DIRECT_COMPLETE | DPM_FLAG_SMART_SUSPEND`.
- Dependencies/integration: shared with `pwm-lpss.c`; ACPI IDs map to BayTrail/Braswell/Broxton-style board descriptions.
- Risks/study notes: the direct-complete suppression for Cherry Trail/Braswell is important because AML may touch PWM registers behind Linux’s back.

## `sources/bpf-next/drivers/pwm/pwm-lpss.c`
- Purpose: shared Intel LPSS PWM core implementing actual waveform programming, state decoding, and runtime-PM-aware enable/disable.
- Important symbols/config: exported `pwm_lpss_*_info` tables define `clk_rate`, `npwm`, `base_unit_bits`, `bypass`, and AML quirks; `pwm_lpss_prepare()` computes `base_unit` and `on_time_div`; `PWM_SW_UPDATE` handshaking is enforced before every write.
- Dependencies/integration: consumed by both PCI and platform wrappers; relies on runtime PM being active around register access; supports up to `LPSS_MAX_PWMS`.
- Risks/study notes: writing while `PWM_SW_UPDATE` is still set can freeze updates, so `pwm_lpss_wait_for_update()` is the key safety logic; polarity is fixed to normal in `get_state()` and the interface is built around a single control register per PWM.

## `sources/bpf-next/drivers/pwm/pwm-lpss.h`
- Purpose: tiny shared header for the Intel LPSS PWM family.
- Important symbols/config: defines `struct pwm_lpss_chip`, `LPSS_MAX_PWMS`, and extern declarations for boardinfo tables exported by `pwm-lpss.c`.
- Dependencies/integration: bridges transport drivers and the shared core through `struct pwm_lpss_boardinfo` from `<linux/platform_data/x86/pwm-lpss.h>`.
- Risks/study notes: no behavior here; it is only the ABI surface tying the split implementation together.

## `sources/bpf-next/drivers/pwm/pwm-max7360.c`
- Purpose: PWM subdriver for the MAX7360 MFD, using the newer waveform-oriented PWM core callbacks.
- Important symbols/config: fixed period `2 ms`; `struct max7360_pwm_waveform` stores `duty_steps` and `enabled`; `round_waveform_tohw()/fromhw()` translate between generic waveform API and 8-bit hardware duty plus GPIO-enable bit.
- Dependencies/integration: parent `regmap` from `max7360` MFD, reused parent OF node via `device_set_of_node_from_dev()`, asynchronous platform probe.
- Risks/study notes: only normal polarity and duty changes are supported; disabling puts the output Hi-Z immediately; this is a good example of the kernel’s waveform-based PWM API rather than the older state API.

## `sources/bpf-next/drivers/pwm/pwm-mc33xs2410.c`
- Purpose: PWM driver for the NXP MC33XS2410 high-side switch over SPI, plus exported low-level register helpers.
- Important symbols/config: frequency is encoded by `PWM_FREQ_STEP` + `PWM_FREQ_COUNT`; `mc33xs2410_pwm_apply()` maps unsupported 0% cases into disable/100%-normal workarounds depending on polarity; helper functions `mc33xs2410_read_reg_ctrl/diag` and `mc33xs2410_modify_reg` are exported.
- Dependencies/integration: SPI transfers are 16-bit words with a pipelined read protocol; probe also disables the watchdog, enters normal mode, and creates an auxiliary `"hwmon"` device.
- Risks/study notes: period granularity is coarse and piecewise; configuration is explicitly non-atomic; the 0% duty workaround changes semantics depending on polarity and enabled state.

## `sources/bpf-next/drivers/pwm/pwm-mediatek.c`
- Purpose: general-purpose MediaTek PWM driver using the waveform API and per-channel clocks, with many SoC-specific register-layout variants.
- Important symbols/config: `struct pwm_mediatek_of_data` captures channel count, register offsets, `pwm45_fixup`, and optional 26 MHz clock-select register; waveform conversion computes `clkdiv`, `width`, and `thres`; write path reference-counts clocks and writes channel enable bits in a shared top register.
- Dependencies/integration: requires `"top"`, `"main"`, and per-channel `"pwmN"` clocks with exclusive rate locks; DT match table supplies layout data for many SoCs.
- Risks/study notes: cached per-channel clock rates are central to both rounding and reverse conversion; `enable = 0` can mean either fully disabled or too-small duty, so `fromhw` reports a minimal period with zero duty rather than “disabled”.

## `sources/bpf-next/drivers/pwm/pwm-meson.c`
- Purpose: Amlogic Meson PWM driver built from mux/divider/gate clocks plus high/low counters for two channels.
- Important symbols/config: `meson_pwm_calc()` computes clock rate and high/low counts; `meson_pwm_data` differentiates older and newer IP revisions by clock-parent strategy and support for constant/polarity bits; channel clocks are constructed dynamically with `clk_mux`, `clk_divider`, and `clk_gate`.
- Dependencies/integration: DT match data selects legacy hard-coded parents, DT-indexed parents, or direct SoC clocks; shared `REG_MISC_AB` writes are spinlock-protected.
- Risks/study notes: on hardware without polarity support, inverted mode is emulated by swapping duty meaning and `get_state()` cannot recover true requested polarity; disabled inverted output may be emulated with an almost-100% waveform.

## `sources/bpf-next/drivers/pwm/pwm-microchip-core.c`
- Purpose: driver for Microchip FPGA corePWM soft IP, with optional shadow-register synchronization.
- Important symbols/config: period is globally shared via `PRESCALE` and `PERIOD`; duty is expressed as `POSEDGE`/`NEGEDGE` rather than percentage; `sync_update_mask` and `update_timestamp` track channels whose writes only take effect next cycle.
- Dependencies/integration: one enabled clock, MMIO region, DT property `microchip,sync-update-mask`, 16 PWM channels.
- Risks/study notes: 0% duty is modeled by pushing one edge out of range because equal posedge/negedge does not mean constant output; period cannot change while other channels are enabled; readback may need to sleep until a pending sync update has landed.

## `sources/bpf-next/drivers/pwm/pwm-mtk-disp.c`
- Purpose: MediaTek display/backlight PWM driver for several SoC-specific display PWM blocks.
- Important symbols/config: `struct mtk_pwm_data` gives enable/con0/con1/commit/bls_debug register layout; `mtk_disp_pwm_apply()` derives `clk_div`, `period`, and `high_width`, optionally toggling commit or BLS debug bits depending on variant.
- Dependencies/integration: requires `"main"` and `"mm"` clocks; single PWM channel; DT compatible selects register map variant.
- Risks/study notes: only normal polarity is supported; clock enable/disable is tracked by a private `enabled` flag rather than solely hardware state; some SoCs need manual double-buffer/commit handling before reads or writes.

## `sources/bpf-next/drivers/pwm/pwm-mxs.c`
- Purpose: Freescale MXS PWM driver with per-channel active/period registers and selectable clock dividers.
- Important symbols/config: `PERIOD_CDIV()` chooses among a non-linear divider table `cdiv_shift[]`; apply computes period/duty cycles, writes `PWM_ACTIVE0` then `PWM_PERIOD0`, and sets polarity bits there.
- Dependencies/integration: MMIO + one clock + `stmp_reset_block()` during probe; number of channels comes from DT property `fsl,pwm-number`.
- Risks/study notes: probe always resets the block even if firmware may already have it running; apply leaves the clock on only while channel is enabled and returns `-EINVAL` if no divider fits the requested period.

## `sources/bpf-next/drivers/pwm/pwm-ntxec.c`
- Purpose: PWM output driver for the Netronix embedded controller MFD.
- Important symbols/config: fixed time base `125 ns`; `ntxec_pwm_set_raw_period_and_duty_cycle()` interleaves high/low byte writes to minimize transient inconsistent state; no `get_state()` is implemented because hardware lacks readable state.
- Dependencies/integration: uses parent `ntxec` regmap and reuses parent OF node for the child PWM device.
- Risks/study notes: zero duty is handled by disabling the channel because of a hardware oddity where later nonzero writes misbehave unless `ENABLE` is cycled; enable path also disables an auto-off timer.

## `sources/bpf-next/drivers/pwm/pwm-omap-dmtimer.c`
- Purpose: PWM implementation on top of TI OMAP dual-mode timers.
- Important symbols/config: integrates via `struct omap_dm_timer_ops`; `pwm_omap_dmtimer_config()` computes timer load/match values from requested period/duty; `pwm_omap_dmtimer_set_polarity()` stops and restarts the timer because active polarity changes are unsupported in-place.
- Dependencies/integration: binds to a timer referenced by DT phandle `ti,timers`; optional `ti,prescaler` and `ti,clock-source` configure the underlying timer; uses timer-specific platform data from the timer device.
- Risks/study notes: active reconfiguration can produce mixed old/new periods, called out in the file header; correctness depends on the timer driver’s ops implementation, so this file is mostly glue plus timing arithmetic.

## `sources/bpf-next/drivers/pwm/pwm-pca9685.c`
- Purpose: PCA9685 16-channel 12-bit PWM driver using the waveform API, plus one extra synthetic “ALL_LED” channel.
- Important symbols/config: chip-wide `PRESCALE` sets output frequency, so `pca9685_prescaler_can_change()` guards period changes; `struct pca9685_waveform` stores 4 LED on/off bytes and the chosen prescale; runtime PM maps to MODE1 sleep state.
- Dependencies/integration: I2C + `regmap`, OF/ACPI support, optional properties `invert` and `open-drain`; register cache is configured carefully because `ALL_LED` writes affect all per-channel registers.
- Risks/study notes: only the currently sole enabled channel may change prescale; request/free track enabled channels in a bitmap rather than hardware alone; waveform API exposes duty offset, which matches this chip unusually well.

## `sources/bpf-next/drivers/pwm/pwm-pxa.c`
- Purpose: PXA PWM driver for PXA25x/27x/168/910 with optional second channel on some platform IDs.
- Important symbols/config: `pxa_pwm_config()` derives `prescale`, `PV`, and `DC`, using `PWMDCR_FD` for 100% duty; OF bindings intentionally expose one device per channel and force single-channel semantics regardless of legacy multi-channel platform IDs.
- Dependencies/integration: MMIO + one clock + optional reset control; uses `of_pwm_single_xlate` for DT consumers.
- Risks/study notes: only normal polarity is supported; enable/disable is implemented indirectly through clock lifetime and zero-duty programming, so it is worth checking carefully when reasoning about actual inactive behavior.
