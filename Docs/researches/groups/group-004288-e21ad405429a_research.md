## `sources/bpf-next/sound/soc/codecs/hdmi-codec.c`
- **Purpose:** Generic ASoC HDMI/DisplayPort codec shim that turns parent HDMI encoder callbacks (`struct hdmi_codec_pdata.ops`) into ALSA DAIs, controls, ELD handling, IEC958 status handling, DAPM widgets, and jack reporting.
- **Important symbols/config:** `struct hdmi_codec_priv` is the core state carrier: platform ops/data copy, raw/parsing ELD, channel-map control state, mutex/busy flag, IEC958 status bytes, jack/proc state. `hdmi_codec_stereo_chmaps`, `hdmi_codec_8ch_chmaps`, and `hdmi_codec_channel_alloc[]` encode CEA speaker/channel-allocation policy. `HDMI_RATES`, `I2S_FORMATS`, `SPDIF_FORMATS`, and `hdmi_codec_formats` define runtime capabilities.
- **Dependencies:** Uses ALSA SoC core, PCM chmap helpers, IEC958 helpers, DRM ELD parsing/allocation helpers, and the external HDMI codec ABI from `<sound/hdmi-codec.h>`. The actual hardware work is delegated to parent driver callbacks such as `audio_startup`, `get_eld`, `hw_params`, `prepare`, `mute_stream`, `hook_plugged_cb`, `get_dai_id`.
- **Integration role:** Registers one or two DAIs dynamically (`i2s-hifi`, `spdif-hifi`) based on platform data, exposes PCM controls (`IEC958`, `ELD`, chmap), constrains playback from ELD at startup, and forwards stream format/infoframe state via `struct hdmi_codec_params`.
- **Risks:** Stream concurrency is intentionally limited to one active stream via `busy`. `hdmi_codec_startup()` calls `audio_startup()` before `get_eld()` / ELD constraints; on later failure it exits without calling `audio_shutdown()`, so cleanup depends on parent-driver tolerance. `chmap_idx` stores a CA ID and is later used as an index into `hdmi_codec_8ch_chmaps`; this works only because that table is ordered by CA ID.
- **Study notes:** `hdmi_codec_fill_codec_params()` is the key handoff point: it derives speaker allocation from ELD plus IEC958 non-audio state, initializes the HDMI audio infoframe, and updates ALSA channel-map exposure. `plugged_cb()` plus `set_jack()` show the hotplug path.

## `sources/bpf-next/sound/soc/codecs/ics43432.c`
- **Purpose:** Minimal fixed-function capture-only ASoC component for ICS-43432-class I2S MEMS microphones.
- **Important symbols/config:** `ICS43432_RATE_MIN/MAX` enforce the datasheet rate window; `ICS43432_FORMATS` allows `S24_LE` and `S32`. `ics43432_dai` exposes only a capture stream, 1-2 channels, continuous rates.
- **Dependencies:** Pure platform driver with optional OF matching; no regmap, no controls, no DAPM graph, no private state.
- **Integration role:** Lets a machine driver bind a non-configurable digital microphone as a codec endpoint with correct capture capabilities.
- **Risks:** Extremely narrow implementation surface: no runtime configurability, no explicit bus-format validation, and no power-management hooks. Any board-specific quirks must be handled outside this file.
- **Study notes:** This is effectively a capability declaration wrapper around `devm_snd_soc_register_component()`.

## `sources/bpf-next/sound/soc/codecs/idt821034.c`
- **Purpose:** SPI ASoC driver for a 4-channel IDT821034 telephony/voice codec with audio routing, per-channel gain/mute, TDM slot programming, and optional GPIO exposure through SLIC pins.
- **Important symbols/config:** `struct idt821034` caches codec-wide config, per-channel power/slots/SLIC state, gain state, max channel counts, and `gpio_chip`. The low-level protocol is wrapped by `idt821034_8bit_write/read()` and `idt821034_2x8bit_write()`. Key programming helpers are `idt821034_set_channel_power()`, `idt821034_set_codec_conf()`, `idt821034_set_channel_ts()`, `idt821034_set_slic_conf()`, `idt821034_set_gain_channel()`.
- **Dependencies:** Uses SPI, ALSA controls/DAPM/DAI ops, and optionally gpiolib. Audio format support is deliberately narrow: 8 kHz only, `A_LAW`/`MU_LAW`, DSP_A/DSP_B, 8-bit sample width constraint.
- **Integration role:** Machine driver must configure TDM slots via `set_tdm_slot`; startup then constrains channel counts to the configured active slots. DAPM power events map DAC/ADC widgets to per-channel hardware power bits. GPIO mode reuses the codec’s SLIC sideband signals as 20 GPIOs.
- **Risks:** If TDM slots are never configured, startup clamps stream channels to 0 and the stream is unusable. Gain controls are stored/programmed as raw coefficient values rather than direct dB register fields, so debugging requires understanding the coefficient math in `idt821034_set_gain_channel()`. GPIO readback is asymmetrical with write and requires `bitrev8()`.
- **Study notes:** `idt821034_reset_audio()` and `idt821034_reset_gpio()` are the best overview of default codec state. The DAPM/controls layer is mostly a cached front-end over those low-level setters.

## `sources/bpf-next/sound/soc/codecs/inno_rk3036.c`
- **Purpose:** Rockchip RK3036 internal codec driver for playback/headphone output, using MMIO regmap plus a GRF syscon selection step.
- **Important symbols/config:** `struct rk3036_codec_priv` holds base/regmap/clock/device. Custom control `Anti-pop Switch` manipulates paired fields in `INNO_R09`. DAPM models DAC power, VREF/clock supplies, DACs, headphone mixers/PGAs/switches, and outputs. `rk3036_codec_dai_set_fmt()` programs master/slave, format, and inversion; `rk3036_codec_dai_hw_params()` programs sample width and frame width.
- **Dependencies:** Relies on the register definitions in `inno_rk3036.h`, the `rockchip,grf` syscon phandle, and `acodec_pclk`.
- **Integration role:** On platform probe it maps registers, writes GRF `GRF_ACODEC_SEL`, enables the peripheral clock, and registers a single playback DAI (`rk3036-codec-dai`).
- **Risks:** Visible topology is playback-only; there is no capture DAI or route support here. No reg defaults/cache policy are defined, so behavior assumes direct register programming is sufficient. Bias handling only special-cases STANDBY/OFF with precharge/discharge writes.
- **Study notes:** The DAPM graph is small and hardware-specific. The GRF write is essential platform glue, not codec-local state.

## `sources/bpf-next/sound/soc/codecs/inno_rk3036.h`
- **Purpose:** Shared RK3036 codec register/bitfield header.
- **Important symbols/config:** Defines register offsets `INNO_R00`..`INNO_R10`, field masks/shifts for bus format, DAC word length/frame length, DAC/headphone enables, anti-pop fields, gain range constants, and charge-current presets.
- **Dependencies:** Consumed by `inno_rk3036.c`; no standalone logic.
- **Integration role:** Encodes the MMIO ABI for the RK3036 codec block and its analog control bits.
- **Risks:** Some macro names preserve hardware/doc spelling quirks such as `ANITPOP`; consumers must use the provided constants rather than assume normalized naming. Comments note headphone gain up to `6db`, but the driver’s user-visible volume range stops at `0db`.
- **Study notes:** `INNO_R10_MAX_CUR` is a composite convenience macro used during bias transitions.

## `sources/bpf-next/sound/soc/codecs/isabelle.c`
- **Purpose:** Large TI “Isabelle” low-power codec driver exposing a very rich analog/digital routing graph over I2C/regmap.
- **Important symbols/config:** `isabelle_reg_defs[]` seeds regmap defaults. The file is dominated by ASoC enums/controls for RX/TX source muxes, sidetone routing, analog mic selection, mixer switches, and many TLV volume controls. `isabelle_dapm_widgets[]` and `isabelle_intercon[]` define the main topology: two DAIs in, two DAIs out, multiple DL/RX/DPGA/DAC paths, sidetone paths, AMIC/DMIC capture paths, and multiple analog output drivers.
- **Dependencies:** Depends heavily on register constants from `isabelle.h`, plus regmap/I2C and ALSA SoC DAPM. No DT/OF matching is present in the visible code; binding is via I2C device ID.
- **Integration role:** Registers four DAIs: three playback-facing (`isabelle-dl1`, `isabelle-dl2`, `isabelle-lineout`) and one capture (`isabelle-ul`). `isabelle_hw_params()` only supports 20-bit or 32-bit samples and sample rates 8-48 kHz. `isabelle_set_dai_fmt()` supports master/slave plus I2S/left-justified/PDM.
- **Risks:** The route/control matrix is large and string-driven; machine-driver naming mismatches will silently break paths. The filter/bypass control set is dense and easy to misread. The file includes interrupt/status register definitions indirectly through the header, but this visible implementation does not use them for jack or fault handling.
- **Study notes:** Best read as three layers: reg defaults, control/mux declarations, then the DAPM graph. `isabelle_hs_mute()`, `isabelle_hf_mute()`, and `isabelle_line_mute()` show how per-playback DAI semantics map onto different DAC soft-ramp registers.

## `sources/bpf-next/sound/soc/codecs/isabelle.h`
- **Purpose:** Register map and bitfield header for the Isabelle codec.
- **Important symbols/config:** Defines the full register address set, interface format bits (`ISABELLE_AIF_FMT_MASK`, `ISABELLE_AIF_MS`), sample-width/rate encodings, and the `ISABELLE_CHIP_EN` power bit.
- **Dependencies:** Included by `isabelle.c`; no executable logic.
- **Integration role:** Supplies the symbolic ABI used by regmap and ASoC control declarations.
- **Risks:** Some interface constants are raw encoded values rather than pre-shifted masks, so callers must pair them correctly with `update_bits()`. `ISABELLE_MAX_REGISTER` is broad (`0xFF`) relative to the used register list.
- **Study notes:** The header is enough to map most control names in `isabelle.c` back to hardware registers.

## `sources/bpf-next/sound/soc/codecs/jz4725b.c`
- **Purpose:** ASoC driver for the Ingenic JZ4725B internal codec using an indirect register-access window (`RGADW`/`RGDATA`) wrapped by regmap callbacks.
- **Important symbols/config:** `struct jz_icdc` carries regmap plus MMIO base. Low-level access is via `jz4725b_codec_io_wait()`, `jz4725b_codec_reg_read()`, and `jz4725b_codec_reg_write()`. Controls cover DAC/ADC/mixer/output gains, deemphasis, ADC HPF, mic mode, and mic boost. DAPM models DAC/ADC, mixer, line-in, mics, out stage, mic bias, and headphone outputs.
- **Dependencies:** Requires MMIO resource plus enabled `aic` clock. Uses custom regmap callbacks because codec registers are not directly memory-mapped.
- **Integration role:** `jz4725b_codec_hw_params()` maps ALSA sample width/rate into codec bitfields separately for playback and capture. `jz4725b_out_stage_enable()` waits on hardware ramp-up/down IFR bits during DAPM transitions.
- **Risks:** Indirect register transactions poll hardware state; failures here block all codec access. The out-stage DAPM event adds potentially long waits. No explicit `set_fmt()` exists, so serial format assumptions are external to this driver.
- **Study notes:** `jz4725b_codec_dev_probe()` writes two “CONFIG” register groups that look datasheet-mandated rather than user-facing. TR1/TR2 are deliberately excluded from regmap access.

## `sources/bpf-next/sound/soc/codecs/jz4740.c`
- **Purpose:** Very small ASoC driver for the JZ4740 internal codec with only two 32-bit codec registers.
- **Important symbols/config:** `JZ4740_REG_CODEC_1/2` and their bitfields define all visible hardware control. Controls expose master playback/capture gain, playback switch, and mic boost. DAPM graph is simple: ADC, DAC, input mixer, output mixer, line input, and stereo outputs.
- **Dependencies:** Uses direct MMIO regmap with defaults and regcache. Platform binding is by OF compatible `ingenic,jz4740-codec`.
- **Integration role:** `jz4740_codec_hw_params()` only programs sample-rate selection bits. `jz4740_codec_set_bias_level()` handles suspend/wakeup quirks, including a reset pulse and `regcache_sync()` when leaving OFF.
- **Risks:** Interface format and sample-width behavior are fixed by DAI capabilities and external wiring; the driver does not program them. The suspend flag can only be cleared through reset, so cache coherence matters.
- **Study notes:** This file is a good contrast with later Ingenic codecs: much smaller topology and no indirect register bus.

## `sources/bpf-next/sound/soc/codecs/jz4760.c`
- **Purpose:** ASoC driver for the Ingenic JZ4760 codec, again using an indirect register window but with a richer analog topology than JZ4725B.
- **Important symbols/config:** `struct jz_codec` holds device/regmap/MMIO. Bias sequencing is in `jz4760_codec_set_bias_level()`. Playback startup forces the `SYSCLK` DAPM pin on so DMA keeps clocking even if audible outputs are off. `jz4760_codec_mute_stream()` waits for hardware gain-ramp flags. DAPM covers HP out, line out, BTL out, line/mic inputs, source muxes, ADC/DAC, PCM/headphone playback mixers, and MICBIAS.
- **Dependencies:** Requires enabled `aic` clock and MMIO resource; regmap uses custom read/write callbacks and raw defaults.
- **Integration role:** `jz4760_codec_codec_init_regs()` seeds default routing and base policy: PCM to HP path, mic1 capture default, serial+I2S enabled, IRQ masks, 12 MHz crystal, NOMAD DAC, AGC disabled. `jz4760_codec_hw_params()` maps ALSA width/rate into AICR/CCR2.
- **Risks:** No `set_fmt()` op is exposed, so the initialized serial/I2S mode is assumed stable. Polling on HP ramp and mute ramp can delay transitions or fail noisily if hardware flags never assert. Capture trigger forcing bias ON is subtle and easy to miss when tracing power behavior.
- **Study notes:** The DAPM `SYSCLK` output is not an audio pin; it is a clock-keepalive trick for playback robustness.

## `sources/bpf-next/sound/soc/codecs/jz4770.c`
- **Purpose:** ASoC driver for the Ingenic JZ4770 codec, structurally similar to JZ4760 but with split ADC/DAC interface registers and a distinct line-out path.
- **Important symbols/config:** Separate register enums for DAC and ADC AICR/FCR, plus HP/line-out control. `jz4770_codec_set_bias_level()`, `startup()/shutdown()`, and `pcm_trigger()` mirror the JZ4760 power/clock model. `hpout_event()` waits for RUP/RDO flags around headphone power. `adc_poweron_event()` adds a fixed 1-second post-power-up delay. `jz4770_codec_codec_init_regs()` seeds default PCM routing, serial+I2S, IRQ masks, disabled AGC, LR swap state, and cap-less HP mode.
- **Dependencies:** Same indirect regmap pattern as other Ingenic codecs, with enabled `aic` clock and OF compatible `ingenic,jz4770-codec`.
- **Integration role:** Provides one duplex DAI with sample-width/rate mapping in `jz4770_codec_hw_params()`, plus DAPM routes for HP, line out, mic, line in, ADC, DAC, and SYSCLK.
- **Risks:** The 1-second ADC power-on delay is operationally significant. Several “disable X” comments correspond to setting, not clearing, swap bits, so bit polarity is non-obvious and datasheet cross-checking matters. Missing-register sentinels are explicitly excluded from regmap readability/writability.
- **Study notes:** Compared with JZ4760, this driver separates line-out source selection from headphone source selection and models line-out mute as dedicated PGAs.

## `sources/bpf-next/sound/soc/codecs/lm4857.c`
- **Purpose:** Tiny I2C ASoC amplifier driver for the LM4857, exposing only controls and a mode-based DAPM demux.
- **Important symbols/config:** Four 6-bit registers (`MVOL`, `LVOL`, `RVOL`, `CTRL`). `lm4857_mode_values/texts` encode the hardware mode multiplexer: Off, Earpiece, Loudspeaker, Loudspeaker+Headphone, Headphone. Controls expose mono/stereo volumes, 3D switches, fast wakeup, and earpiece gain.
- **Dependencies:** Uses I2C/regmap and ASoC component APIs. No DAI is registered.
- **Integration role:** Acts as an analog endpoint component in a larger ASoC card; DAPM routes map the single `IN` input through the mode demux to `LS`, `HP`, or `EP` outputs.
- **Risks:** There is no visible OF match table, only I2C ID matching. Functionality depends heavily on the mode enum; volumes alone do nothing if the demux is not set to a live output mode.
- **Study notes:** This is essentially a control-and-routing shell around a very small register map.
