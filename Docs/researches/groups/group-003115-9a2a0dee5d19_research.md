## `sources/bpf-next/drivers/ptp/ptp_vmw.c`
- Purpose: minimal VMware virtual PTP clock driver that exposes host-provided time via a VMware hypercall and binds only when ACPI device `VMW0005` is present on VMware x86 guests.
- Important symbols: `ptp_vmw_pclk_read()` wraps `vmware_hypercall3(VMWARE_CMD_PCLK_GETTIME)` and returns a 64-bit nanosecond value; `ptp_vmw_clock_info` implements only `gettime64`, with all adjustment/set/enable callbacks returning `-EOPNOTSUPP`.
- Dependencies/integration: uses ACPI platform probing, `x86_hyper_type` gating in `ptp_vmw_init()`, and the kernel PTP core via `ptp_clock_register()`/`ptp_clock_unregister()`.
- Risks: global singleton pointers (`ptp_vmw_clock`, `ptp_vmw_acpi_device`) imply one-device assumptions; no time adjustment support; hypercall failure collapses to `-EIO`; init returns bare `-1` instead of a named errno.
- Study notes: this is read-only PTP plumbing with almost all policy delegated to VMware firmware/hypervisor behavior.

## `sources/bpf-next/drivers/pwm/Kconfig`
- Purpose: top-level Kconfig menu for the Linux PWM subsystem plus per-controller driver enablement.
- Important configuration: `PWM` enables the core; `PWM_DEBUG` adds validation/logging paths used heavily in `core.c`; `PWM_PROVIDE_GPIO` exposes waveform-capable chips as GPIO providers; many driver `config PWM_*` entries encode bus/arch dependencies and module names.
- Dependencies/integration: several entries `select` helper subsystems such as `REGMAP_MMIO`, `REGMAP_I2C`, `AUXILIARY_BUS`, `STMP_DEVICE`, and Rust support through `PWM_TH1520` -> `RUST_PWM_ABSTRACTIONS`.
- Risks: Kconfig is the feature gate for optional core behaviors, so debug/GPIO/chardev expectations differ by config; some entries encode non-obvious constraints like paired module/built-in requirements or ACPI/OF exclusivity.
- Study notes: for this subset, the visible drivers map directly to named configs in this file; `RUST_PWM_ABSTRACTIONS` shows the core is already accommodating Rust PWM drivers.

## `sources/bpf-next/drivers/pwm/Makefile`
- Purpose: build map from `CONFIG_PWM*` symbols to object files for the PWM subsystem.
- Important symbols: `obj-$(CONFIG_PWM) += core.o` makes the subsystem core unconditional once PWM is enabled; each visible driver has a matching object line, including split drivers like `pwm-dwc-core.o` and `pwm-dwc.o`.
- Dependencies/integration: reflects the Kconfig surface exactly; `CONFIG_PWM_LPSS` builds shared code plus bus-specific frontends; `CONFIG_PWM_TH1520` maps to Rust-produced `pwm_th1520.o`.
- Risks: build/link expectations depend on symbol consistency with Kconfig; mismatches here would silently drop drivers.
- Study notes: use this alongside Kconfig to understand which files are standalone drivers versus shared support code.

## `sources/bpf-next/drivers/pwm/core.c`
- Purpose: PWM subsystem core implementing chip registration, consumer lookup/request lifecycle, waveform/state APIs, sysfs export, chardev IOCTL ABI, optional GPIO emulation, debugfs, and DT/ACPI/static-table discovery.
- Important symbols/configuration: `pwm_lock` protects global chip registry `pwm_chips`; `pwmchip_lock()` switches between spinlock/mutex per chip via `chip->atomic`; waveform helpers (`pwm_wf_valid`, `pwm_wf2state`, `pwm_state2wf`, `pwm_set_waveform_might_sleep`) support new waveform-capable drivers; legacy state path centers on `__pwm_apply()`/`pwm_apply_might_sleep()`/`pwm_apply_atomic()`.
- Dependencies/integration: ties into OF (`of_pwm_get`, `of_pwm_xlate_with_flags`), ACPI (`acpi_pwm_get`), static lookup tables (`pwm_add_table`), sysfs class `pwm`, chardev minors, `trace/events/pwm.h`, debugfs, and optionally `CONFIG_PWM_DEBUG` and `CONFIG_PWM_PROVIDE_GPIO`.
- Risks: semantics differ between waveform drivers and `.apply()` drivers; exact/rounded waveform behavior is subtle and validated only if drivers implement both round directions correctly; request/release and suspend/export logic depend on careful flag transitions under locks; char-device IOCTLs expose ABI-sensitive structs from `<uapi/linux/pwm.h>`.
- Study notes: this file is the contract layer for all visible PWM drivers; when studying any backend, first classify it as waveform-based (`write_waveform`) or state-based (`apply`), because core behavior, GPIO support, and chardev exposure differ.

## `sources/bpf-next/drivers/pwm/pwm-ab8500.c`
- Purpose: PWM backend for ST-Ericsson AB8500 MFD hardware, exposing one PWM per platform device instance.
- Important symbols: `ab8500_pwm_apply()` converts requested period/duty into AB8500’s 1024-step/different-divisor encoding across `AB8500_PWM_OUT_CTRL1/2/7`; `ab8500_pwm_get_state()` reconstructs period/duty from register fields; `ab8500_pwm_chip.hwid` maps `pdev->id - 1`.
- Dependencies/integration: uses ABX500 MFD register helpers, `devm_pwmchip_alloc()`, and the core `.apply`/`.get_state` path; probe rejects invalid `pdev->id` outside `1..31`.
- Risks: only normal polarity is supported; period space is sparse/discrete and requests below the supported minimum are rejected; disabled output is emulated as low because hardware lacks explicit zero-duty representation.
- Study notes: the long frequency table comment is the key to the driver’s rounding model and hardware limits.

## `sources/bpf-next/drivers/pwm/pwm-adp5585.c`
- Purpose: PWM driver for ADP5585/ADP5589 MFD chips, configuring a single PWM output on the R3 pin.
- Important symbols: `pwm_adp5585_request()`/`free()` mux the pin between PWM and GPIO; `pwm_adp5585_apply()` programs 16-bit on/off counts at a fixed 1 MHz oscillator; chip variant data lives in `struct adp5585_pwm_chip` and the platform ID table.
- Dependencies/integration: depends on parent `adp5585_dev` regmap/register-layout data, uses `device_set_of_node_from_dev()` to inherit firmware node from the parent, and hooks into the core through `.request`, `.free`, `.apply`, `.get_state`.
- Risks: only normal polarity; disabling clears `ADP5585_PWM_EN` and drives low immediately; period is clamped to `ADP5585_PWM_MAX_PERIOD_NS`, so state can differ from request; comments note atomic execution but unverified wait-for-period semantics.
- Study notes: variant support is purely register-address selection via `driver_data`.

## `sources/bpf-next/drivers/pwm/pwm-airoha.c`
- Purpose: PWM driver for Airoha EN7581 hardware where 33 logical channels share only 8 waveform generators (“buckets”).
- Important symbols: bucket allocator/state in `struct airoha_pwm_bucket` and `airoha_pwm_get_generator()`; register helpers for GPIO vs SIPO flash maps; fixed tick model (`4 ms` period granularity, `255` duty granularity); SIPO refresh path in `airoha_pwm_sipo_init()`.
- Dependencies/integration: regmap from parent syscon, OF-only binding `airoha,en7581-pwm`, and standard `.apply`/`.get_state`; uses core serialization to mutate shared bucket accounting safely.
- Risks: channel configuration is globally coupled because reusing/recycling buckets affects shared hardware state; only normal polarity; period clamped to 4 ms..1 s with coarse rounding; SIPO channels require extra side-effectful refresh sequencing.
- Study notes: the interesting part is not per-channel PWM math but shared-generator allocation and the distinction between normal GPIO channels and SIPO-backed channels.

## `sources/bpf-next/drivers/pwm/pwm-apple.c`
- Purpose: single-channel Apple SoC PWM driver using MMIO cycle counters and a fixed input clock.
- Important symbols: `APPLE_PWM_CTRL`, `APPLE_PWM_ON_CYCLES`, `APPLE_PWM_OFF_CYCLES`; `apple_pwm_apply()` converts ns to cycle counts and triggers updates by writing control bits; `apple_pwm_get_state()` reads back cycles and reconstructs timing.
- Dependencies/integration: platform MMIO resource plus enabled clock, OF match `apple,s5l-fpwm`, standard `.apply`/`.get_state`.
- Risks: only normal polarity despite hardware invert bit existing in register definitions; on/off counts saturate at `0xffffffff`; writes are shadowed until control write; no explicit handling for zero/100% edge cases beyond controller semantics in the file header.
- Study notes: the probe-side guard `clkrate <= NSEC_PER_SEC` exists solely to keep math safe in `.apply`.

## `sources/bpf-next/drivers/pwm/pwm-argon-fan-hat.c`
- Purpose: waveform-based PWM adapter for the Argon40 Fan HAT over I2C, with a fixed ~30 kHz period.
- Important symbols: `ARGON40_FAN_HAT_PERIOD_NS`, register `0x80`, and waveform ops `round_waveform_tohw`, `round_waveform_fromhw`, `write_waveform`; hardware format is just a `u8` duty percentage.
- Dependencies/integration: I2C SMBus writes only, OF match `argon40,fan-hat`; relies on PWM core waveform support instead of `.apply`.
- Risks: no readback path because reads stop the fan; no polarity/offset support; duty is quantized to 0..100 percent and the core’s cached state may be the only readable state.
- Study notes: this is a clean example of the newer waveform API for hardware with simple percentage semantics.

## `sources/bpf-next/drivers/pwm/pwm-atmel-hlcdc.c`
- Purpose: PWM backend for the Atmel/Microchip HLCDC backlight PWM block.
- Important symbols: `atmel_hlcdc_pwm_apply()` selects slow/system clock, computes prescaler and 8-bit duty field `PWMCVAL`, applies chip-specific errata flags, and toggles `ATMEL_HLCDC_PWM`; suspend/resume replay state and manage `periph_clk`.
- Dependencies/integration: parent `struct atmel_hlcdc`, regmap/clock framework, OF match data carrying errata, and classic `pwmchip_add()`/`remove()`.
- Risks: only one channel and `.apply` only; duty cannot represent full 100% because hardware tops out at `255/256`; errata materially alter valid clock choices/dividers.
- Study notes: clock-source selection and errata are the core logic; unlike many simpler drivers, period feasibility depends on both clock family and silicon revision.

## `sources/bpf-next/drivers/pwm/pwm-atmel-tcb.c`
- Purpose: PWM driver built on Atmel Timer Counter Blocks, exposing two PWM outputs that share a timer channel and therefore must share period/divider constraints.
- Important symbols: per-output cached config in `struct atmel_tcb_pwm_device`; request path reads existing TC register state; `atmel_tcb_pwm_config()` chooses divisors and enforces same-period coupling across the paired PWM group; `chip->atomic = true`.
- Dependencies/integration: syscon regmap to parent TCB registers, parent clocks (`tX_clk`, `slow_clk`, optional `gclk`), OF match data giving counter width/gclk capability, suspend/resume register backup.
- Risks: paired outputs cannot independently choose period/divider; many paths directly manipulate shared TC channel state under a spinlock; hardware semantics around duty 0/full and polarity are special-cased in software-trigger behavior.
- Study notes: this is a good example of a backend whose constraints are cross-channel, not just per-PWM.

## `sources/bpf-next/drivers/pwm/pwm-atmel.c`
- Purpose: main Atmel PWM controller driver covering multiple hardware revisions with either shared or separate duty/period update registers.
- Important symbols: revision data tables (`atmel_sam9rl_pwm_data`, `atmel_sama5_pwm_data`, `mchp_sam9x60_pwm_data`); pending-update tracking via `update_pending`, `atmel_pwm_set_pending()`, `atmel_pwm_wait_nonpending()`; `.apply` uses fast duty-only update when period/polarity stay unchanged.
- Dependencies/integration: MMIO registers, prepared clock, OF match data, devm PWM chip registration; `atmel_pwm_enable_clk_if_on()` preserves clock availability if boot firmware left channels active.
- Risks: file header already notes a software bug where disabled-state polarity changes are not honored; update-latency handling polls ISR bits and can time out; period sizing depends on prescaler and per-revision register width.
- Study notes: the distinction between V1 and V2 register layouts is abstracted cleanly, but update-pending semantics are the real subtlety.

## `sources/bpf-next/drivers/pwm/pwm-axi-pwmgen.c`
- Purpose: waveform-based driver for Analog Devices AXI PWM Generator HDL IP.
- Important symbols: hardware waveform struct `axi_pwmgen_waveform { period_cnt, duty_cycle_cnt, duty_offset_cnt }`; round/read/write ops map directly onto period/duty/offset registers and commit via `AXI_PWMGEN_REG_RSTN_LOAD_CONFIG`; `axi_pwmgen_setup()` validates magic/version and reads channel count.
- Dependencies/integration: MMIO regmap, ADI common version macros, one mandatory AXI clock and optional external PWM clock, exclusive clock-rate lock, OF match `adi,axi-pwmgen-2.00.a`.
- Risks: writes re-synchronize all enabled channels, so one channel’s update can glitch others; only normal polarity; minimum period rounds up to one tick; hardware/channel count depends on HDL synthesis result read at runtime.
- Study notes: this is one of the clearest demonstrations of the PWM core’s full waveform path, including duty offset.

## `sources/bpf-next/drivers/pwm/pwm-bcm-iproc.c`
- Purpose: Broadcom iProc four-channel PWM controller driver with explicit prescaler, period, and duty registers per channel.
- Important symbols: `iproc_pwmc_apply()` searches prescaler values to fit requested period/duty into 16-bit counters; `iproc_pwmc_enable()`/`disable()` enforce documented 400 ns delays; `get_state()` reconstructs timing from clock rate and prescaler.
- Dependencies/integration: MMIO, enabled clock, OF match `brcm,iproc-pwm`, standard `.apply`/`.get_state`.
- Risks: apply disables the channel before rewriting, so updates are not glitch-free; no explicit validation that duty <= period beyond arithmetic fit; period too small or too large yields `-EINVAL`.
- Study notes: polarity is supported and stored in the common control register, unlike several simpler drivers in this subset.

## `sources/bpf-next/drivers/pwm/pwm-bcm-kona.c`
- Purpose: Broadcom Kona PWM driver for six channels with unusual “trigger/smooth” update semantics and no true disable bit.
- Important symbols: `kona_pwmc_prepare_for_settings()`/`apply_settings()` implement the hardware’s required trigger handshake; `kona_pwmc_disable()` emulates disable by programming zero duty/period; `kona_pwmc_set_polarity()` needs the clock enabled even when PWM is off.
- Dependencies/integration: MMIO, raw clock enable/disable, OF match `brcm,kona-pwm`, core `.apply`.
- Risks: comments describe several hardware quirks, especially constant-high behavior if trigger/smooth are mishandled and output state dependence on clock gating; enabling before configuring preserves legacy behavior but may glitch.
- Study notes: this backend is mostly about sequencing register writes safely around the trigger bit.

## `sources/bpf-next/drivers/pwm/pwm-bcm2835.c`
- Purpose: two-channel BCM2835 PWM driver for Raspberry Pi-class hardware.
- Important symbols: `bcm2835_pwm_apply()` computes 32-bit `period_cycles`/`duty_cycles`, enforces minimum period count `2`, updates shared control bits for mode/polarity/enable; probe grabs an exclusive clock rate.
- Dependencies/integration: MMIO, enabled clock, OF match `brcm,bcm2835-pwm`, atomic-safe chip flag, PM ops only gate the clock.
- Risks: no `.get_state`, so core state is request-cache based; period overflow/underflow is explicitly guarded but full precision depends on rounded cycle counts; suspend/resume does not restore registers, only the clock.
- Study notes: the max-period derivation comment explains the exact overflow boundary for the 32-bit counter.

## `sources/bpf-next/drivers/pwm/pwm-berlin.c`
- Purpose: Marvell Berlin four-channel PWM driver with a peculiar prescaler implementation.
- Important symbols: `berlin_pwm_config()` uses clock rate and optionally a special 4096 prescale mode; `berlin_pwm_set_polarity()`, `enable()`, `disable()` operate on per-channel register blocks; suspend/resume snapshots raw register state in `struct berlin_pwm_channel`.
- Dependencies/integration: MMIO, enabled clock, OF match `marvell,berlin-pwm`, core `.apply`.
- Risks: only the 4096 prescaler mode is considered useful because intermediate prescales are documented as effectively broken/useless; no `.get_state`, so restored/requested state may diverge from hardware if changed externally.
- Study notes: the big comment about bogus prescaler moduli is the key hardware insight.

## `sources/bpf-next/drivers/pwm/pwm-brcmstb.c`
- Purpose: Broadcom BCM7038/STB two-channel PWM driver that derives output from a variable-frequency stage feeding a constant-frequency stage.
- Important symbols: `brcmstb_pwm_config()` searches a power-of-two-like `cword` to derive a usable base rate and then programs `PWM_PERIOD`/`PWM_ON`; `brcmstb_pwm_enable_set()` toggles output-enable, start, and open-drain bits.
- Dependencies/integration: MMIO, clock, OF match `brcm,bcm7038-pwm`, PM ops only gate the clock, `.apply` supports normal polarity only.
- Risks: period/duty range depends on the two-stage clocking model and 8-bit on/period registers; 100% duty is handled specially; no readback path.
- Study notes: understanding the `cword` math is essential because the hardware is not a direct counter-based PWM.

## `sources/bpf-next/drivers/pwm/pwm-clk.c`
- Purpose: adapter that exposes a duty-cycle-capable clock as a single PWM device.
- Important symbols: `pwm_clk_apply()` translates PWM period into `clk_set_rate()` and duty into `clk_set_duty_cycle()`, tracking `clk_enabled` separately because the clk API lacks state queries.
- Dependencies/integration: purely clock framework based, OF match `clk-pwm`, uses `pwmchip_add()`/`remove()` rather than devm add/remove.
- Risks: no `.get_state`; enabling happens before reprogramming so output can transiently use old settings; disabled-line level and 0%/100% behavior depend entirely on the underlying clock driver.
- Study notes: this is not real PWM hardware support, but a bridge from the PWM consumer API to the clock provider API.

## `sources/bpf-next/drivers/pwm/pwm-clps711x.c`
- Purpose: very small CLPS711X PWM driver exposing two channels backed by nibble-wide duty fields in a shared register.
- Important symbols: `.request` caches a fixed period from the input clock into `pwm->args.period`; `.apply` requires that exact period and programs a 4-bit duty value into `PMPCON`.
- Dependencies/integration: MMIO register pointer plus clock handle, OF match `cirrus,ep7209-pwm`, simple `.request`/`.apply`.
- Risks: period is not configurable; duty resolution is only 16 steps; only normal polarity; no explicit clock enabling in this driver, so it assumes the clock is readable without runtime management.
- Study notes: good example of a backend encoding hardware constraints through `pwm->args.period` rather than runtime rounding.

## `sources/bpf-next/drivers/pwm/pwm-crc.c`
- Purpose: Intel Crystal Cove PMIC PWM/backlight driver using PMIC regmap registers.
- Important symbols: `crc_pwm_calc_clk_div()` maps requested period to the PMIC’s divisor field; `.apply` sequences `BACKLIGHT_EN`, `PWM0_DUTY_CYCLE`, and `PWM0_CLK_DIV`; `.get_state` reconstructs timing from divisor and 8-bit duty level.
- Dependencies/integration: parent `intel_soc_pmic` regmap, single-channel platform child, core `.apply`/`.get_state`.
- Risks: hard maximum period `PWM_MAX_PERIOD_NS`; only normal polarity; enable semantics are tied to backlight control as well as PWM output-enable.
- Study notes: unlike most MMIO drivers, this one is really programming PMIC policy registers rather than a standalone PWM block.

## `sources/bpf-next/drivers/pwm/pwm-cros-ec.c`
- Purpose: host-side PWM proxy that exposes ChromeOS EC-controlled PWM channels/types through the kernel PWM API.
- Important symbols: EC command helpers `cros_ec_pwm_set_duty()`/`get_duty()` use `EC_CMD_PWM_SET_DUTY` and `EC_CMD_PWM_GET_DUTY`; `use_pwm_type` switches between generic channel indices and DT-specific semantic PWM types like keyboard/display backlight.
- Dependencies/integration: ChromeOS EC command transport, OF compatibility `google,cros-ec-pwm` or `google,cros-ec-pwm-type`, and `.apply`/`.get_state`; `cros_ec_num_pwms()` probes channel count by reading until EC returns invalid parameter.
- Risks: period is effectively fixed to `EC_PWM_MAX_DUTY`; EC merges “disabled” with zero duty, so the driver emulates enable as duty>0; supported channel count can be probe-time dynamic and error-code dependent.
- Study notes: the DT binding mismatch with normal PWM cells is handled manually by pre-populating `pwm->args.period`.

## `sources/bpf-next/drivers/pwm/pwm-dwc-core.c`
- Purpose: shared core logic for Synopsys DesignWare PWM timer blocks, exported in namespace `dwc_pwm`.
- Important symbols: `__dwc_pwm_configure_timer()` converts duty/high/low times into timer load counts, forces user-defined PWM mode, and handles enable sequencing; `.apply` requires inverted polarity only; `.get_state` reads timer registers and reconstructs duty/period using `dwc->clk_ns`.
- Dependencies/integration: relies on `struct dwc_pwm` and register macros from `pwm-dwc.h`, runtime PM calls on the parent device, and `dwc_pwm_alloc()` returning a preinitialized `pwm_chip`.
- Risks: hardware cannot do 0%/100% because both high and low counts must be at least one clock period; `clk_ns` defaults to `10` in alloc and must match actual clocking assumptions from the frontend/platform.
- Study notes: this file is reusable per-controller logic; actual bus binding and MMIO mapping live in `pwm-dwc.c`.

## `sources/bpf-next/drivers/pwm/pwm-dwc.c`
- Purpose: PCI frontend for the DesignWare PWM core, supporting Intel Elkhart Lake-class devices.
- Important symbols: `ehl_pwm_info` describes number/size of PWM sub-blocks; `dwc_pwm_init_one()` allocates one `pwm_chip` per MMIO slice; suspend/resume saves raw timer context in each `dwc_pwm.ctx[]`.
- Dependencies/integration: PCI enable/iomap, shared `dwc_pwm_alloc()` core helper, runtime PM, and PCI ID table mapping device `0x4bb7`.
- Risks: suspend refuses if any PWM is enabled by a consumer; no visible clock discovery/update to override `dwc->clk_ns`, so correctness depends on assumed timing model in shared core; multiple chips are multiplexed from one PCI BAR.
- Study notes: the split between this frontend and `pwm-dwc-core.c` is architectural, not functional.

## `sources/bpf-next/drivers/pwm/pwm-dwc.h`
- Purpose: shared internal header for DesignWare PWM core/frontends.
- Important symbols: register offsets/macros for eight timers, control bits (`DWC_TIM_CTRL_EN`, `MODE_USER`, `PWM`), context structs, `struct dwc_pwm_info`, `struct dwc_pwm_drvdata`, and inline MMIO accessors.
- Dependencies/integration: imports module namespace `dwc_pwm`; consumed by both `pwm-dwc-core.c` and `pwm-dwc.c`.
- Risks: `struct dwc_pwm` stores `clk_ns` rather than a clock handle/rate, so frontends must keep that scalar accurate; all timer count limits and register layout assumptions centralize here.
- Study notes: this header is effectively the private ABI between the shared core and bus-specific wrappers.

## `sources/bpf-next/drivers/pwm/pwm-ep93xx.c`
- Purpose: PWM driver for Cirrus Logic EP93xx SoCs, one channel per platform device.
- Important symbols: `ep93xx_pwm_apply()` handles polarity changes only while disabled, enables the clock around register access, computes period/duty counts, and orders TERM_COUNT vs DUTY_CYCLE writes carefully if active.
- Dependencies/integration: MMIO, named clock `pwm_clk`, OF match `cirrus,ep9301-pwm`, standard `.apply`.
- Risks: count fields are effectively 16-bit-limited; enabling/disabling manipulates the clock directly and register access requires clock-on; no `.get_state`, so external reconfiguration would not be observed by the core.
- Study notes: polarity handling is the most delicate part because the clock must be enabled even when the PWM is otherwise off.
