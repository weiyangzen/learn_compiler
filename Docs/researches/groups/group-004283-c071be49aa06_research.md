## `sources/bpf-next/sound/soc/codecs/cs530x.c`
- Purpose: shared ASoC core for Cirrus CS4282/4302/4304/4308/5302/5304/5308 parts, covering ADC-only, DAC-only, and full codec variants with dynamic control/DAPM population by detected `devtype`.
- Important symbols: `cs530x_reg_defaults`; register access filters `cs530x_readable_register()` / `cs530x_writeable_register()`; DAPM event handlers `cs530x_adc_event()` / `cs530x_dac_event()`; DAI ops `cs530x_set_fmt()`, `cs530x_hw_params()`, `cs530x_set_tdm_slot()`; clock helpers `cs530x_set_bclk()`, `cs530x_set_pll_refclk()`, `cs530x_set_pll()`, `cs530x_set_sysclk()`.
- Configuration model: sample-rate families are encoded into coarse register enums, BCLK is derived from PCM or TDM params, and widget/control sets are added incrementally for 2/4/8-channel variants. `cs530x_probe()` also reads optional `cirrus,in-hiz-pinXX` device properties to program input Hi-Z pins.
- Dependencies: Linux regulator/GPIO/regmap frameworks, ASoC component/DAI/DAPM APIs, and bus-specific wrappers via exported `cs530x_regmap_i2c`, `cs530x_regmap_spi`, and `cs530x_probe`.
- Integration role: this file is the reusable implementation layer that bus drivers can call after creating `struct cs530x_priv` and regmap; it decides runtime channel limits after reading `CS530X_DEVID`.
- Risks: `cs530x_put_volsw_vu()` always writes `CS530X_IN_VOL_CTRL5`, so output volume controls appear to trigger the input VU latch instead of `CS530X_OUT_VOL_CTRL5`; `cs530x_set_tdm_slot()` validates only `tx_mask` and ignores `rx_mask`; `cs530x_hw_params()` updates sample-rate bits without checking the `regmap_update_bits()` return value; TDM slot selection programs slot position bits but does not visibly enable TDM mode here.
- Study notes: the power-pop strategy is in the DAPM event callbacks, which batch mute/unmute across ADC/DAC pairs and assert the VU bit only after the last paired widget finishes powering.

## `sources/bpf-next/sound/soc/codecs/cs530x.h`
- Purpose: internal ABI for the CS530x family driver, defining device IDs, register addresses, bitfields, variant enum values, and `struct cs530x_priv`.
- Important symbols: device IDs like `CS530X_2CH_CODEC_DEV_ID`; register map anchors such as `CS530X_CLK_CFG_0`, `CS530X_SIGNAL_PATH_CFG`, `CS530X_IN_VOL_CTRL*`, `CS530X_OUT_VOL_CTRL*`; audio format/TDM masks; clock source constants; `enum cs530x_type`; `struct cs530x_priv`.
- Configuration content: expresses the family’s coarse clock-rate bins, sample-rate bins, TDM slot groups, mute/VU semantics, pad mux bits, and sysclk/pll source selection.
- Dependencies: kernel register macros (`BIT`, `GENMASK`), regmap/regulator/GPIO types, and ASoC DAI type references in the private struct.
- Integration role: the `.c` file depends on this header for all hardware encoding; bus glue code will also need the exported regmap configs and `cs530x_probe()` declaration.
- Risks: there are overlapping definitions for the same VU bit (`CS530X_IN_VU` and `CS530X_INOUT_VU`), which can blur intent; the header bakes in exact register encodings for multiple silicon variants, so any datasheet drift would affect both bus configs and mixer logic at once.
- Study notes: the TDM slot macros are not arbitrary masks; they encode only the supported contiguous 2/4/8-slot windows that `cs530x_set_tdm_slot()` accepts.

## `sources/bpf-next/sound/soc/codecs/cs53l30.c`
- Purpose: ASoC capture driver for the CS53L30, exposing analog ADC and digital microphone routing, gain/noise-gate controls, TDM slot mapping, clocking, mute GPIO handling, and runtime PM.
- Important symbols: `struct cs53l30_private`; regmap defaults/access policy; mixer/control enums for ADC/DMIC routing; clock tables `cs53l30_mclk_coeffs[]` and `cs53l30_mclkx_coeffs[]`; DAI ops `cs53l30_set_sysclk()`, `cs53l30_set_dai_fmt()`, `cs53l30_pcm_hw_params()`, `cs53l30_set_dai_tdm_slot()`, `cs53l30_mute_stream()`.
- Configuration model: `set_sysclk()` maps external `MCLKX` to internal `MCLK` dividers, `hw_params()` then looks up an exact `(mclk_rate, sample_rate)` tuple; routing between ADC and DMIC inputs is exposed both as user controls and DAPM muxes; `cirrus,use-sdout2` switches between one- and two-data-pin output graphs.
- Dependencies: I2C/regmap/clk/regulator/GPIO frameworks, ASoC core, device tree properties, and `cirrus_read_device_id()` from `cirrus_legacy.h`.
- Integration role: the codec is capture-only (`cs53l30_dai` exposes only `.capture`), so machine drivers must provide clocking and any TDM slot layout before streaming.
- Risks: `cs53l30_set_dai_tdm_slot()` ignores `tx_mask` entirely and programs locations from `rx_mask`; `cs53l30_pcm_hw_params()` hard-fails if `set_sysclk()` never established a supported internal MCLK; power-down timing in `cs53l30_set_bias_level()` depends on `PDN_DONE` polling and can stretch substantially when digital soft-ramp is enabled.
- Study notes: the route tables are split so `component_probe()` can choose between a single SDOUT line carrying all channels or split SDOUT1/SDOUT2 output paths.

## `sources/bpf-next/sound/soc/codecs/cs53l30.h`
- Purpose: register/bitfield definition header for CS53L30, including reset defaults, clock/TDM helper macros, mute-pin semantics, ADC/DMIC control fields, and interrupt bits.
- Important symbols: register addresses `CS53L30_*`; default-value macros such as `CS53L30_PWRCTL_DEFAULT`; TDM helpers `CS53L30_ASP_TDMTX_CTL(x)` and `CS53L30_ASP_TDMTX_ENx(x)`; power and mute field encodings; `CS53L30_DEVICE_INT_MASK`.
- Configuration content: the header captures most of the user-visible control encoding used by the `.c` file, especially ASP formatting, MCLK division, ADC noise gate behavior, PGA/digital gain register layout, and mute pin wiring.
- Dependencies: plain macro header consumed by the driver; no private struct here.
- Integration role: this is the hardware contract for regmap defaults and all `regmap_update_bits()` calls in `cs53l30.c`.
- Risks: `CS53L30_IN3M_BIAS_MASK` shifts by `CS53L30_IN4M_BIAS_SHIFT`, which appears wrong for an IN3M field; `CS53L30_MUTE_ASP_SDOUTx_PDN` is defined without a parameter but references `x`, so the macro is unusable as written; these issues are harmless only if the bad macros stay unused.
- Study notes: `CS53L30_ASP_TDMTX_ENx(x)` counts backward from `EN6`, matching the device’s reversed byte-enable register order and explaining the write loop in `cs53l30_set_dai_tdm_slot()`.

## `sources/bpf-next/sound/soc/codecs/cx20442.c`
- Purpose: unusual ASoC codec shim for the CX20442 voice modem, where mixer/power state changes are translated into V.253 AT commands sent over a TTY line discipline instead of a normal control bus.
- Important symbols: `struct cx20442_priv`; power-state register cache emulation via `cx20442_read_reg_cache()` / `cx20442_write()`; V.253 translation helpers `cx20442_pm_to_v253_vls()` and `cx20442_pm_to_v253_vsp()`; exported line discipline `v253_ops`; fixed-rate mono DAI `cx20442_dai`.
- Dependencies: TTY subsystem, regulator framework, ASoC DAPM/component APIs. No regmap or I2C/SPI bus is involved.
- Integration role: machine code is expected to bind the line discipline and place the component pointer in `tty->disc_data`; once the first modem response arrives, `v253_receive()` marks the modem usable and enables pop-delay handling.
- Risks: `cx20442_write()` updates `reg_cache` before validating the translated state or verifying TTY write success, so cache and hardware can diverge on errors; only a small subset of PM-bit combinations map to V.253 states, so unsupported DAPM combinations return `-EINVAL`; there is no visible locking around `tty` access or cache mutation.
- Study notes: the DAPM graph is mostly a declarative approximation of modem voice paths, while the real hardware state machine is the AT-command emission logic in `cx20442_write()`.

## `sources/bpf-next/sound/soc/codecs/cx20442.h`
- Purpose: tiny export header exposing the `v253_ops` line discipline for external users.
- Important symbols: `extern struct tty_ldisc_ops v253_ops;`.
- Dependencies: implicitly tied to the TTY subsystem and the implementation in `cx20442.c`.
- Integration role: allows machine/platform code to register or reference the modem-specific line discipline without duplicating declarations.
- Risks: the interface surface is intentionally minimal, so all behavioral coupling lives in the `.c` file; external users need to know the `tty->disc_data` contract from implementation details, not from this header.
- Study notes: this is effectively a public handshake point between ASoC card glue and the modem line-discipline layer.

## `sources/bpf-next/sound/soc/codecs/cx2072x.c`
- Purpose: full-featured ASoC codec driver for Conexant CX20721/CX20723, with custom-width register access, clock/PLL programming, I2S interface setup, DAPM routing, jack detection, and runtime PM.
- Important symbols: `struct cx2072x_priv`; large reg-default table and `cx2072x_reg_init[]`; custom regmap callbacks `cx2072x_reg_read()` / `cx2072x_reg_write()` with `cx2072x_register_size()`; audio setup helpers `cx2072x_config_pll()` and `cx2072x_config_i2spcm()`; DAIs `cx2072x-hifi`, `cx2072x-dsp`, `cx2072x-aec`; jack helpers `cx2072x_enable_jack_detect()` / `cx2072x_jack_status_check()`.
- Configuration model: the driver programs PLL output from MCLK, derives BCLK from sample rate and frame size, then writes several packed I2S/PCM control registers. DAPM describes port-centric playback/capture routing across named pins `PORTA`..`PORTM`.
- Dependencies: I2C, regmap with custom bus ops, clocks, runtime PM, GPIO-backed jack detection via `snd_soc_jack_gpio`, and ASoC DAPM/component/DAI APIs.
- Integration role: this file owns both low-level bus transactions and high-level routing; platform code mainly supplies the I2C device, MCLK, and optionally jack wiring.
- Risks: `cx2072x_config_i2spcm()` uses local unions `reg1`, `reg2`, `reg3`, `reg5`, and `reg6` without zero-initializing them before partial bitfield assignment, so stale stack bits can leak into register writes; `afg_power_ev()` calls `regmap_update_bits(..., 0x00, 0x10)` on power-up, which is a no-op mask and looks wrong; TDM is explicitly unimplemented despite some generic slot/format scaffolding; the jack-detect path is hard-coded and the comments admit it is platform-specific.
- Study notes: the driver treats the codec more like a small HDA-style DSP block than a simple register codec; understanding the variable-width register protocol and the bitfield unions is essential before changing audio-interface code.

## `sources/bpf-next/sound/soc/codecs/cx2072x.h`
- Purpose: hardware definition header for CX2072x, containing the HDA-like register map, rate/DAI constants, and C unions that model the packed I2S/PCM control registers.
- Important symbols: register addresses `CX2072X_*`; rate/DAI IDs like `CX2072X_RATES_DSP`, `CX2072X_DAI_HIFI`, `CX2072X_DAI_DSP`; control-register unions `cx2072x_reg_i2spcm_ctrl_reg1..6` and `cx2072x_reg_digital_bios_test2`.
- Configuration content: the header mixes top-level function block registers, per-port gains/power state, DSP/EQ/DRC locations, and bitfield layouts for serial-port programming.
- Dependencies: consumed directly by `cx2072x.c`; relies on standard integer types and ALSA rate macros.
- Integration role: this is the ABI map that lets the driver use regmap while still handling 1-, 2-, and 4-byte register widths manually.
- Risks: `CX2072X_MCLK_PLL` and `CX2072X_MCLK_EXTERNAL_PLL` are both `1`, which suggests either aliasing or a stale constant; `CX2072X_RATES_DSP` advertises only 48 kHz even though the `.c` file has PLL logic for more sample rates; the bitfield unions encode hardware layout in compiler-dependent C bitfields, so any misuse outside the intended environment is fragile.
- Study notes: the packed unions are central to the driver’s I2S programming path; changes there affect raw register images, not just symbolic fields.

## `sources/bpf-next/sound/soc/codecs/da7210.c`
- Purpose: ASoC driver for the Dialog DA7210 codec over I2C or SPI, with local register definitions, mixer/volume controls, DAPM graph, PLL programming, and bus-specific hidden-register patches.
- Important symbols: local register/bitfield macros; PLL lookup table `da7210_pll_div[]`; policy controls `da7210_put_alc_sw()` and `da7210_put_noise_sup_sw()`; DAI ops `da7210_hw_params()`, `da7210_set_dai_fmt()`, `da7210_set_dai_sysclk()`, `da7210_set_dai_pll()`, `da7210_mute()`; bus patches `da7210_regmap_i2c_patch[]` and `da7210_regmap_spi_patch[]`.
- Configuration model: `probe()` pre-enables most functional blocks via per-widget enable bits, while DAPM later toggles the preferred standby bits in `STARTUP2/3`; PLL can run bypassed or from one of a fixed set of supported MCLK values; the DAI is always configured for a 64-bit frame.
- Dependencies: regmap, ASoC core, I2C/SPI transport layers, and no separate public header for register definitions.
- Integration role: dual-bus support is achieved by two regmap configs plus different startup patch sequences; machine drivers must still call `set_sysclk()` and, when needed, `set_pll()`.
- Risks: `da7210_set_dai_fmt()` hardcodes 64-bit frame length regardless actual stream geometry; `da7210_hw_params()` only selects PLL FS/bypass behavior and assumes PLL divisors were programmed separately if required; the ALC and noise-suppression controls have cross-register preconditions that can make user-space writes fail with `-EINVAL`; probe logs the version twice.
- Study notes: the hidden-register patching is part of device bring-up, especially on SPI where the driver must pulse chip select via dummy accesses and switch register pages before unlocking analog test registers.
