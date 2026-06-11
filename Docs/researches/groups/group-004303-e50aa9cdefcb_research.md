## `sources/bpf-next/sound/soc/codecs/rt1011.c`
- Purpose: full ASoC I2C codec driver for the Realtek RT1011 smart amplifier. It owns regmap setup, ALSA mixer controls, DAPM graph, DAI ops, calibration flow, device-property parsing, suspend/resume, and component/i2c registration.
- Important symbols/configuration: `init_list` and `rt1011_reg[]` seed hardware defaults; `rt1011_reg_init()` reapplies a short boot patch; `rt1011_volatile_register()` and `rt1011_readable_register()` define regmap visibility; `rt1011_snd_controls[]` exposes channel routing, TDM layout, receiver/speaker mode, bulk BQ/DRC coefficient upload, R0 calibration/load, and I2S reference.
- Integration role: `rt1011_hw_params()`, `rt1011_set_dai_fmt()`, `rt1011_set_component_sysclk()`, `rt1011_set_component_pll()`, and `rt1011_set_tdm_slot()` connect ALSA PCM/TDM settings to hardware register programming. DAPM widgets/routes gate power domains and invoke `rt1011_dac_event()` around DAC power transitions.
- Dependencies: Linux ASoC core, regmap, I2C, ACPI/OF matching, device properties, workqueues, and `rl6231_pll_calc()` from `rl6231.h` for PLL math. Register names, bit masks, enums, and `struct rt1011_priv` come from `rt1011.h`.
- Risks/study notes: calibration is invasive and bypasses regcache in `rt1011_calibrate()`, with long sleeps and magic register sequences; failure detection around `count`/`chk_cnt` is brittle; BQ/DRC mode selection is string-matched on control names; many register writes ignore return codes; several user controls only act when DAPM bias is `SND_SOC_BIAS_OFF`, so behavior depends on machine driver power sequencing.

## `sources/bpf-next/sound/soc/codecs/rt1011.h`
- Purpose: hardware ABI header for RT1011, defining register addresses, bitfields, clock/PLL enums, control payload structures, and the driver private state.
- Important symbols/configuration: dense register map from `RT1011_RESET` through `RT1011_MAX_REG`; masks for clock routing, TDM formatting, power bits, STP/R0 calibration, mono routing, and receiver/speaker mode; `RT1011_BQ_DRC_NUM` and `struct rt1011_bq_drc_params` define the bulk coefficient control ABI.
- Integration role: all `.c` register access is expressed through these constants; `struct rt1011_priv` stores component/regmap pointers, clock state, calibration state, advanced-mode coefficient buffers, and user-facing mode state.
- Dependencies: includes only core C definitions; driver behavior assumes these symbolic ranges line up with regmap readable/volatile filters in `rt1011.c`.
- Risks/study notes: the header mixes raw register layout, user-control ABI, and runtime state; several register ranges are represented only by start/end sentinel macros, so correctness depends on switch-range usage in the `.c` file.

## `sources/bpf-next/sound/soc/codecs/rt1015.c`
- Purpose: ASoC I2C driver for RT1015/variant smart amplifiers, handling register defaults, mixer controls, boost mode policy, bypass-boost calibration, DAPM sequencing, DAI configuration, PM, and registration.
- Important symbols/configuration: `i2s_default_platform_data` seeds `power_up_delay_ms`; `rt1015_reg[]` is the regcache default table; controls expose DAC volume/mute, boost mode, mono LR select, bypass-boost toggle, and DAC output control; `rt1015_calibrate()` runs a fixed hardware state machine when bypass boost is first enabled.
- Integration role: `r1015_dac_event()` and `rt1015_amp_drv_event()` program different startup/shutdown sequences depending on `bypass_boost`; `rt1015_hw_params()/set_dai_fmt()/set_component_sysclk()/set_component_pll()/set_tdm_slot()` map ALSA interface settings into TDM/clock registers.
- Dependencies: ASoC/regmap/I2C/OF/ACPI, `sound/rt1015.h` for platform data, and `rl6231_pll_calc()` plus `rl6231_get_clk_info()` from `rl6231.h`.
- Risks/study notes: calibration is only gated by `bypass_boost` and `cali_done`; resume recalibrates if `cali_done` is set, which may have audible/runtime cost; many control paths use raw magic writes; TDM RX slot logic assumes stereo source placement and rejects TX slots entirely.

## `sources/bpf-next/sound/soc/codecs/rt1015.h`
- Purpose: RT1015 register/bitfield header plus runtime enums and `struct rt1015_priv`.
- Important symbols/configuration: register map from clocking/TDM/power to smart-boost and class-D internals; masks for DAC volume, TDM mode, PLL source, smart-boost modes, power enables, and DC detect; enums describe clock sources, PLL sources, silicon revisions, boost modes, and bypass-boost states.
- Integration role: `struct rt1015_priv` carries component/regmap pointers, external platform data, runtime clock state, and user-selected boost/calibration flags used heavily by `rt1015.c`.
- Dependencies: includes `<sound/rt1015.h>` for `struct rt1015_platform_data`; the driver relies on these definitions matching reg defaults and readable/volatile filters.
- Risks/study notes: the header is large but only part of the map is actively exercised; some mode names are policy-facing rather than pure hardware description, so changes here affect both register programming and userspace control semantics.

## `sources/bpf-next/sound/soc/codecs/rt1015p.c`
- Purpose: minimal platform-driver wrapper for RT1015P/RT1019P speaker amps that are externally controlled via an `sdb` GPIO instead of direct register programming.
- Important symbols/configuration: `struct rt1015p_priv` contains `sdb` GPIO and a `calib_done` flag; `rt1015p_sdb_event()` asserts/deasserts shutdown and enforces a one-time 300 ms delay on first power-up; DAPM exposes only `"SDB"` and `"Speaker"`.
- Integration role: registers a simple `"HiFi"` DAI with fixed 48 kHz, S24/S32 playback capability so machine drivers can route playback through a GPIO-powered speaker endpoint.
- Dependencies: platform bus, GPIO consumer API, ASoC core, OF/ACPI matching.
- Risks/study notes: there is no codec regmap or explicit error recovery; “calibration” is just a delay latch, not a measured routine; suspend clears `calib_done`, so resume pays the 300 ms startup delay again.

## `sources/bpf-next/sound/soc/codecs/rt1016.c`
- Purpose: ASoC I2C driver for RT1016 amplifier, with a smaller register map and a simpler feature set than RT1011/RT1015.
- Important symbols/configuration: `rt1016_patch[]` is applied after reset at probe; `rt1016_reg[]` seeds regcache; controls expose DAC volume/switch and a DAPM mux for input channel swapping; DAPM graph explicitly models clock, PLL, filter, bias, and class-D power blocks.
- Integration role: `rt1016_hw_params()`, `rt1016_set_dai_fmt()`, `rt1016_set_component_sysclk()`, and `rt1016_set_component_pll()` program the digital audio interface and PLL. Probe validates device ID, resets the part, applies the patch, and registers the component.
- Dependencies: ASoC, regmap, I2C, ACPI/OF, `rl6231_get_clk_info()` and `rl6231_pll_calc()`.
- Risks/study notes: no TDM-slot API, only basic format/clock setup; master mode changes BCLK multiple selection in `hw_params`; patch application failure is downgraded to a warning, so devices can register in a partially initialized state.

## `sources/bpf-next/sound/soc/codecs/rt1016.h`
- Purpose: RT1016 hardware definition header for register addresses, bit masks, clock/PLL enums, and the driver private struct.
- Important symbols/configuration: 8-bit register map ending at `RT1016_PWR_CTRL`; masks for system clock selection, FS/OSR dividers, I2S format/data length, power enables, and PLL fields; `struct rt1016_priv` tracks component, regmap, clock state, and master mode.
- Integration role: the `.c` file’s regmap callbacks, DAPM supplies, and DAI configuration all depend on these symbolic constants.
- Dependencies: standalone header consumed only by the driver and kernel build.
- Risks/study notes: fewer abstractions than newer codecs; the compact map makes it easier to audit, but the meaning of some defaults depends on the post-reset patch in `rt1016.c`.

## `sources/bpf-next/sound/soc/codecs/rt1017-sdca-sdw.c`
- Purpose: SoundWire + SDCA smart amplifier driver for RT1017. It combines SoundWire slave lifecycle, runtime PM/regcache handling, SDCA control exposure, DAPM graph, and stream setup/teardown.
- Important symbols/configuration: `rt1017_sdca_regmap` uses 32-bit register addresses and 8-bit values with MAPLE cache; `rt1017_blind_write[]` is a large post-reset hardware bring-up script; `rt1017_sdca_read_prop()` advertises port 1 sink playback and port 2 source capture; controls expose SDCA UDMPU RX channel selection.
- Integration role: `rt1017_sdca_update_status()` triggers `rt1017_sdca_io_init()` when the SoundWire slave attaches; PCM ops add/remove the slave from SoundWire streams and program SDCA sample-rate control; DAPM events toggle SDCA power states, class-D setup, and feedback path behavior.
- Dependencies: SoundWire core (`sdw_slave`, stream APIs, runtime attach model), ASoC, regmap, runtime PM, and macros/constants from `rt1017-sdca-sdw.h`.
- Risks/study notes: initialization relies on many blind writes with no per-write verification; runtime suspend/resume correctness depends on `first_hw_init`, `hw_init`, and `slave->unattach_request`; only 44.1/48/96/192 kHz are accepted; playback/capture are fixed to one channel each.

## `sources/bpf-next/sound/soc/codecs/rt1017-sdca-sdw.h`
- Purpose: SDCA/SoundWire-specific header for RT1017 entity IDs, SDCA control IDs, a few register constants, rate encodings, the private struct, and regcache defaults.
- Important symbols/configuration: `FUNC_NUM_SMART_AMP`, SDCA entity/control IDs, `RT1017_CLASSD_INT_1`, `RT1017_PWM_TRIM_1`, PWM source-select masks, sample-rate enum values, and `rt1017_sdca_reg_defaults[]`.
- Integration role: the `.c` file constructs SDCA control-register addresses with `SDW_SDCA_CTL(...)`, uses default cache contents from `rt1017_sdca_reg_defaults[]`, and stores runtime SoundWire state in `struct rt1017_sdca_priv`.
- Dependencies: SoundWire register/type headers, regmap, and ASoC.
- Risks/study notes: the reg default table is part hardware snapshot, part SDCA control-state baseline; because the main driver also performs blind writes, understanding final register state requires reading both files together.

## `sources/bpf-next/sound/soc/codecs/rt1019.c`
- Purpose: ASoC I2C driver for RT1019, a simpler mono amplifier codec with clock-tree programming, PLL support, TDM slot selection, and minimal DAPM.
- Important symbols/configuration: `rt1019_reg[]` provides 8-bit-value reg defaults; controls expose DAC playback volume and mono LR selection; `r1019_dac_event()` toggles `RT1019_SDB_CTRL` on power transitions; DAI ops include `set_sysclk` and `set_pll` directly on the DAI rather than component callbacks.
- Integration role: `rt1019_hw_params()` derives several internal divider selections from `pre_div`; `rt1019_set_tdm_slot()` places stereo source slots into the mono amplifier input; probe validates a two-byte device ID and registers the component.
- Dependencies: ASoC, regmap, I2C, OF/ACPI, and `rl6231_get_clk_info()/rl6231_pll_calc()`.
- Risks/study notes: clock programming only accepts selected divider cases (`0`, `1`, `3`); TDM routing assumes stereo data begins at slot 0/2/4/6 or the paired odd slot immediately after; there is no suspend/resume handler in this file.

## `sources/bpf-next/sound/soc/codecs/rt1019.h`
- Purpose: RT1019 register map, bit masks, clock-tree/PLL/TDM definitions, and `struct rt1019_priv`.
- Important symbols/configuration: register constants are 16-bit addressed with 8-bit values; masks cover automatic/manual strap selection, system clock source, FIFO/filter/ASRC divisors, PLL fields, TDM format/width, and slot mapping.
- Integration role: `rt1019.c` uses these definitions for all regmap access, DAI programming, and private-state tracking.
- Dependencies: standalone driver header.
- Risks/study notes: device ID handling is split across two registers and supports two valid IDs; the private struct includes `bclk_ratio`, but the visible `.c` file does not use it.

## `sources/bpf-next/sound/soc/codecs/rt1305.c`
- Purpose: richer ASoC I2C driver for RT1305/RT1306 stereo smart amplifier, including private indexed register windows, large DAPM power graph, PLL/sysclk control, initialization script, and factory-style calibration at probe.
- Important symbols/configuration: `rt1305_ranges[]` maps a private-register bank through `RT1305_PRIV_INDEX/PRIV_DATA`; `init_list` applies initial speaker-protection, DAC/ADC, and power tuning; reg defaults span normal and EQ/biquad registers; controls expose DAC volume and RX channel selection.
- Integration role: `rt1305_hw_params()/set_dai_fmt()/set_component_sysclk()/set_component_pll()` bind ALSA stream settings to hardware. Probe validates device ID, resets, runs `rt1305_calibrate()`, then registers the component. DAPM models extensive analog supplies and class-D gating.
- Dependencies: ASoC, regmap with range windows, I2C, ACPI/OF, and `rl6231_pll_calc()`.
- Risks/study notes: `rt1305_calibrate()` runs at probe before component registration, uses long sleeps, bypasses regcache, writes many magic values, and directly computes R0/DC offsets; the acceptance check uses `R0_UPPER/R0_LOWER` thresholds and writes results into private registers only if both channels pass; readability is reduced by heavy raw sequencing and scarce error handling.

## `sources/bpf-next/sound/soc/codecs/rt1305.h`
- Purpose: RT1305/RT1306 hardware definition header covering public register map, private register window anchors, bit masks, clock/PLL enums, and R0 threshold constants.
- Important symbols/configuration: register addresses from core clocking and audio path through EFUSE/DC calibration; masks for PLL source selection, FS divider, I2S mode/length/polarity, power enables, and clock-detect source; `R0_UPPER`/`R0_LOWER` bound the calibration acceptance range.
- Integration role: used by `rt1305.c` for regmap filters, DAPM supply definitions, DAI programming, and calibration math.
- Dependencies: standalone header, but tightly coupled to regmap range configuration in `rt1305.c`.
- Risks/study notes: naming is inconsistent in places and mixes hardware registers, calibration constants, and power-domain bits; because private-register space is addressed indirectly, auditing any `RT1305_PR_BASE + offset` access requires reading both the range config and this header.
