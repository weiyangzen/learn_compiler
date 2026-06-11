## `sources/bpf-next/include/linux/pinctrl/pinconf-generic.h`
Defines the generic pin configuration ABI used by pinctrl drivers and DT parsers. Core symbols are `enum pin_config_param`, the 8-bit/24-bit packed format helpers (`PIN_CONF_PACKED`, `pinconf_to_config_*`), printable metadata structs (`pin_config_item`, `pinconf_generic_params`), and DT mapping entry points like `pinconf_generic_dt_node_to_map*()`. It depends on pinctrl map types from `linux/pinctrl/machine.h`; integration risk is silent truncation because config arguments are packed into 24 bits, plus driver-specific interpretation of many non-SI/custom arguments.

## `sources/bpf-next/include/linux/pinctrl/pinconf.h`
Declares the `struct pinconf_ops` vtable that pin configuration-capable pinctrl drivers implement. Important hooks are per-pin/group get/set plus optional debugfs renderers; `is_generic` is compiled only with `CONFIG_GENERIC_PINCONF`. This is purely an interface header, so study should focus on return-code conventions (`-ENOTSUPP` vs `-EINVAL`) because they define how the core distinguishes unsupported configs from disabled ones.

## `sources/bpf-next/include/linux/pinctrl/pinctrl-state.h`
Defines the conventional pinctrl state names: `"default"`, `"init"`, `"idle"`, and `"sleep"`. Its role is semantic coordination between device drivers, DT/board descriptions, and pinctrl consumers. Risk is behavioral mismatch: these are just string constants, so misspelling or using nonstandard state names elsewhere bypasses the convention without compile-time checks.

## `sources/bpf-next/include/linux/pinctrl/pinctrl.h`
Primary public pinctrl API and type surface for controller drivers. It defines group/pin/function descriptors (`pingroup`, `pinctrl_pin_desc`, `pinfunction`), GPIO range plumbing, controller vtables (`pinctrl_ops`), controller registration descriptor (`pinctrl_desc`), and lifecycle helpers such as `pinctrl_register_and_init()`, `pinctrl_enable()`, and GPIO range lookup helpers. Dependencies include `pinmux_ops`, `pinconf_ops`, DT support, and module ownership; study risks are config-gated fields under `CONFIG_GENERIC_PINCONF`, deprecated-but-still-exported registration helpers, and the requirement that group/function naming stays consistent across ops tables.

## `sources/bpf-next/include/linux/pinctrl/pinmux.h`
Defines the `struct pinmux_ops` contract for mux-capable pin controllers. Key hooks cover reservation, function enumeration, mux selection, GPIO handoff, and the `strict` policy bit controlling simultaneous GPIO/mux ownership. Integration risk is ownership semantics: drivers must align `function_is_gpio`, `gpio_request_enable`, and `strict` with actual hardware capabilities or the core’s collision checks become incorrect.

## `sources/bpf-next/include/linux/pipe_fs_i.h`
Internal pipe implementation header for VFS/fs code. It defines pipe buffer flags, `pipe_buffer`, ring index representation (`pipe_index_t`, `union pipe_index`), `pipe_inode_info`, buffer operation hooks (`pipe_buf_operations`), many inline occupancy/fullness helpers, and pipe allocation/accounting/resize APIs. Dependencies are deep kernel MM/VFS types (`page`, `file`, `user_struct`, watch queues); main risks are concurrency and ring invariants, especially the power-of-two `ring_size`, head/tail arithmetic via truncated `pipe_index_t`, and buffer lifecycle ordering (`confirm` before `try_steal`, `release` after nulling `buf->ops`).

## `sources/bpf-next/include/linux/pkeys.h`
Abstracts memory protection keys behind an architecture-independent wrapper. With `CONFIG_ARCH_HAS_PKEYS`, arch code provides behavior via `asm/pkeys.h`; otherwise this header installs no-op/fallback stubs such as `arch_max_pkey() == 1`, `vma_pkey() == 0`, allocation failure, and `arch_pkeys_enabled() == false`. Integration role is graceful feature absence, and the main study note is that generic MM code must tolerate “pkey 0 only” behavior without assuming allocation or execute-only support exists.

## `sources/bpf-next/include/linux/pl320-ipc.h`
Minimal declaration header for a PL320 IPC facility. It exports `pl320_ipc_transmit()` and notifier registration/unregistration for inbound events. There is no structure or protocol definition here, so consumers must rely on external implementation for payload format and notifier calling context; that is the main risk.

## `sources/bpf-next/include/linux/platform_data/ad5761.h`
Platform-data contract for AD5721/AD5761-family DAC drivers. The important configuration is `enum ad5761_voltage_range` plus `struct ad5761_platform_data { voltage_range; }`, used to describe fixed board wiring. Risk is straightforward: wrong range selection means the driver programs scaling inconsistent with the analog output stage.

## `sources/bpf-next/include/linux/platform_data/ad7266.h`
Platform data for the AD7266/65 SPI ADC. It exposes fixed board configuration for reference range (`ad7266_range`), sampling mode (`ad7266_mode`), and whether address pins are hard-wired (`fixed_addr`). Integration depends on the board file or platform code matching hardware strap pins exactly; otherwise channel interpretation and voltage scaling will be wrong.

## `sources/bpf-next/include/linux/platform_data/ad7791.h`
Tiny board-data header for the AD7791 ADC. `struct ad7791_platform_data` carries three booleans: `buffered`, `burnout_current`, and `unipolar`. The interface is simple, but those booleans map directly to measurement behavior, so misconfiguration changes input characteristics rather than just optional features.

## `sources/bpf-next/include/linux/platform_data/ad7793.h`
Board-data definition for AD7792/7793-class ADCs, with richer analog-front-end controls. Important symbols are enums for clock source, bias voltage, reference select, excitation current and routing, then `struct ad7793_platform_data` aggregating them plus mode booleans. Risks are hardware-validity constraints encoded only in comments, e.g. some enum values are only legal on AD7795/7796 or with specific excitation currents.

## `sources/bpf-next/include/linux/platform_data/ad7887.h`
Single-field platform-data header for the AD7887 ADC. `en_dual` selects dual-channel mode versus single-channel mode where `AIN1/Vref` is used as the reference input. Integration note: this is a hardware wiring description, so a mismatch changes both channel topology and reference source.

## `sources/bpf-next/include/linux/platform_data/adau17x1.h`
Platform-data types for ADAU17x1/ADAU1761/ADAU1781 audio codecs. It defines microphone bias voltage, JACKDET/DIGMIC pin mode, jack-detect debounce, output modes, and two board structs (`adau1761_platform_data`, `adau1781_platform_data`) describing analog routing and microphone topology. Risk centers on board-specific pin multiplexing and output mode choices because they affect codec register programming and the physical signal path.

## `sources/bpf-next/include/linux/platform_data/adp8860.h`
Large platform-data surface for the ADP8860 backlight/LED driver. It provides symbolic constants for LED routing, blink timing, backlight channel masks, fade curves/timers, ambient-light filter constants, current conversion macros, and `struct adp8860_backlight_platform_data` bundling ALS thresholds, current levels, optional LED-class exposure, and gain-down behavior. Study note: many fields are raw register-domain values with helper macros but little type safety, so invalid ranges or board copy/paste errors are easy.

## `sources/bpf-next/include/linux/platform_data/adp8870.h`
ADP8870 variant of the backlight/LED platform-data API. It mirrors the ADP8860 structure but adds PWM assignment and extra ambient-light levels/comparator thresholds (`L4`, `L5`). Integration risk is similar: this is highly hardware-specific configuration expressed as mostly `u8` fields, so semantic mistakes compile cleanly but misprogram brightness/ALS behavior.

## `sources/bpf-next/include/linux/platform_data/ads7828.h`
Optional platform data for the TI ADS7828 ADC/hwmon driver. It describes whether inputs are differential, whether an external reference is used, and the external reference voltage in millivolts. The header’s role is limited to analog scaling and channel-mode description; incorrect `vref_mv` directly corrupts reported measurements.

## `sources/bpf-next/include/linux/platform_data/amd_qdma.h`
Platform-data header for AMD QDMA DMA-engine integration. It defines queue matching info (`qdma_queue_info.dir`, cast via `QDMA_FILTER_PARAM`) and `qdma_platdata` with MM-channel count, first IRQ index, slave map, and DMA device pointer. Dependencies are the DMAengine API and `dma_slave_map`; study risk is loose typing through `void *` filter parameters and the assumption that platform-provided queue counts and IRQ base align with hardware instantiation.

## `sources/bpf-next/include/linux/platform_data/amd_xdma.h`
Platform-data equivalent for AMD XDMA. `xdma_chan_info` identifies channel direction, and `xdma_platdata` provides max channel count plus slave-map array metadata. Integration is simpler than QDMA but has the same risk pattern: DMA channel discovery/filtering relies on external code passing the right `void *` cookie and consistent `device_map_cnt`.

## `sources/bpf-next/include/linux/platform_data/ams-delta-fiq.h`
Defines fixed offsets into a shared FIQ buffer used by AMS Delta platform code and interrupt-driven device handlers. The macros describe metadata slots (`FIQ_MASK`, `FIQ_HEAD_OFFSET`, `FIQ_IRQ_PEND`, etc.) and the circular buffer start. This is an ABI-like shared-memory contract; the main risk is that every producer/consumer must agree on exact offsets and semantics because there is no struct or versioning.

## `sources/bpf-next/include/linux/platform_data/apds990x.h`
Platform data for the APDS990x proximity/ambient-light sensor. Important parts are LED-current constants, tunable optical conversion factors in `apds990x_chip_factors`, the shared scale `APDS_PARAM_SCALE`, and callbacks for IRQ resource setup/release in `apds990x_platform_data`. Study note: the conversion factors are board-optics calibration data, so correctness depends on enclosure/window characteristics rather than just chip defaults.

## `sources/bpf-next/include/linux/platform_data/arm-ux500-pm.h`
Declares UX500 power-management hooks around PRCMU/GIC coordination and initialization. Exported functions cover IRQ pending checks, GIC decouple/recouple, CPU WFI state inspection, GIC settings copy, and `ux500_pm_init()`. This is a narrow platform integration header; risk comes from call ordering and suspend/resume assumptions, which are not encoded here.

## `sources/bpf-next/include/linux/platform_data/asoc-imx-ssi.h`
i.MX SSI platform-data header for ASoC. It exposes FIQ-related extern symbols, `imx_ssi_platform_data` with flag bits (`DMA`, `AC97`, `NET`, `SYN`, `I2S_SLAVE`) plus AC97 reset callbacks, and `mxc_set_irq_fiq()`. Integration role is board/SoC glue; study risk is that flags combine transport mode and protocol behavior in one bitfield, so incompatible combinations are possible unless validated elsewhere.

## `sources/bpf-next/include/linux/platform_data/asoc-kirkwood.h`
Very small ASoC platform-data header for Kirkwood audio. `struct kirkwood_asoc_platform_data` contains a single `burst` parameter, presumably tuning DMA or bus burst size. There is no validation context here, so the meaning and legal range must be checked in the driver.

## `sources/bpf-next/include/linux/platform_data/asoc-pxa.h`
PXA ASoC/AC97 board-ops API. `pxa2xx_audio_ops_t` supplies PCM lifecycle callbacks, a private pointer, a potentially special-case `reset_gpio`, and per-codec platform-data slots; helpers expose `pxa_set_ac97_info()` and `pxa27x_configure_ac97reset()`. Study note: comments document a silicon-bug workaround on PXA27x, so `reset_gpio` is not generic configuration but a platform quirk path.

## `sources/bpf-next/include/linux/platform_data/asoc-s3c.h`
Samsung audio platform-data header covering AC97 bank selection and I2S/PCM/AC97 glue. Important symbols are `samsung_i2s_type` quirk bits (`QUIRK_PRI_6CHAN`, `QUIRK_SUPPORTS_TDM`, `QUIRK_SUPPORTS_IDMA`, etc.) and `s3c_audio_pdata`, which bundles GPIO configuration callback, DMA filter/cookies, and controller type data. Integration risk is quirk explosion: feature bits define controller capabilities that downstream drivers likely trust, so mismatches lead to bad register programming rather than graceful fallback.

## `sources/bpf-next/include/linux/platform_data/asoc-ti-mcbsp.h`
Platform-data definition for OMAP McBSP audio ports. It exposes optional request/free ops, register layout parameters (`buffer_size`, `reg_size`, `reg_step`), feature booleans (`has_wakeup`, `has_ccr`), and an SoC-specific clock override hook `force_ick_on()`. Study note: the register geometry fields imply the same driver supports multiple McBSP register layouts, making these values ABI-critical for MMIO access.

## `sources/bpf-next/include/linux/platform_data/ata-pxa.h`
Board-data contract for the PXA PATA driver. `struct pata_pxa_pdata` describes DMA DREQ pin, register shift, and IRQ flags. Integration is low-level and hardware-bound; a wrong `reg_shift` would break register addressing across the driver.

## `sources/bpf-next/include/linux/platform_data/atmel.h`
Compatibility header for Atmel power-management code. It conditionally declares `at91_suspend_entering_slow_clock()` when `CONFIG_ATMEL_PM` is enabled, otherwise provides a stub returning `0`. This reduces ifdef spread in callers; the study point is that callers treat “feature absent” as success, so this API does not indicate unsupported status distinctly.

## `sources/bpf-next/include/linux/platform_data/b53.h`
Platform data for Broadcom B53 switch drivers. `struct b53_platform_data` embeds `struct dsa_chip_data` first for DSA registration compatibility, then chip ID, enabled-port mask, and MMIO-specific fields (`big_endian`, `regs`). The “must be first” comment is important integration ABI, and the bitfield plus raw MMIO pointer make layout and endianness correctness critical.

## `sources/bpf-next/include/linux/platform_data/bcm7038_wdt.h`
Minimal platform-data definition for the BCM7038 watchdog driver. The sole field is `clk_name`, indicating which clock to bind. It is simple but fragile to naming mismatches because the header carries no fallback or optionality metadata.

## `sources/bpf-next/include/linux/platform_data/bd6107.h`
Board-data header for the Rohm BD6107 LED driver. `struct bd6107_platform_data` carries a parent `device *` and a default value. Integration note: because `def_value` is untyped beyond `unsigned int`, the semantic unit must be confirmed in the driver before reuse.

## `sources/bpf-next/include/linux/platform_data/bh1770glc.h`
Platform-data API for the BH1770GLC/SFH7770 combined sensor driver. It defines LED-current constants, the neutral glass attenuation scale, and `bh1770_platform_data` with optical attenuation and IRQ resource callbacks. Like `apds990x.h`, the dominant risk is board calibration: `glass_attenuation` influences lux/proximity interpretation and depends on the enclosure.

## `sources/bpf-next/include/linux/platform_data/brcmfmac.h`
Rich platform-data contract for Broadcom FullMAC Wi-Fi devices. It defines supported bus types, SDIO-specific tuning (`brcmfmac_sdio_pd`), country-code translation tables (`brcmfmac_pd_cc*`), per-device identification/config (`brcmfmac_pd_device`), and top-level power/firmware path/device array data (`brcmfmac_platform_data`). Study notes: this is effectively a board-support ABI for the driver, with flexible-array members and boot-order requirements documented in comments; errors in device ID/rev/bus matching or country-code tables silently change runtime behavior.

## `sources/bpf-next/include/linux/platform_data/brcmnand.h`
Platform-data header for Broadcom NAND controllers. `brcmnand_platform_data` describes chip-select, partition probe types, and ECC step/strength preferences. Integration risk is direct: ECC parameters define on-flash compatibility expectations, so mismatches can make existing data unreadable.

## `sources/bpf-next/include/linux/platform_data/clk-da8xx-cfgchip.h`
Platform-data wrapper for the TI DA8xx CFGCHIP clock driver. The only field is a `regmap *cfgchip` syscon handle used to reach shared configuration registers. The main study note is dependency inversion: the clock driver expects another subsystem to provide/regmap the CFGCHIP block.

## `sources/bpf-next/include/linux/platform_data/clk-fch.h`
Small platform-data struct for AMD FCH miscellaneous clocks. `struct fch_clk_data` provides an MMIO base pointer and clock name. There is almost no policy here; correctness depends on the caller binding the right MMIO region to the intended clock instance.

## `sources/bpf-next/include/linux/platform_data/cpuidle-exynos.h`
Declares Exynos-specific cpuidle callbacks. `struct cpuidle_exynos_data` supplies AFTR entry/powerdown functions and optional pre/post hooks around AFTR. Integration role is SoC-specific idle sequencing, and the risk is implicit execution context: these hooks likely run in delicate low-power paths with strict ordering requirements not visible here.

## `sources/bpf-next/include/linux/platform_data/cros_ec_chardev.h`
Userspace-facing ChromeOS EC character-device ABI header. It defines `CROS_EC_DEV_VERSION`, the `cros_ec_readmem` ioctl payload, and three ioctls: `CROS_EC_DEV_IOCXCMD`, `CROS_EC_DEV_IOCRDMEM`, and `CROS_EC_DEV_IOCEVENTMASK`; it depends on `cros_ec_commands.h` for `struct cros_ec_command` and EC memory-map constants. This is the clearest ABI-sensitive file in the set: structure layout, ioctl numbers, and buffer sizing must remain stable for userspace compatibility.
