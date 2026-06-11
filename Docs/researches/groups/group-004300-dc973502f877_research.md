## `sources/bpf-next/sound/soc/codecs/nau8824.c`
- Purpose: full ASoC I2C codec driver for NAU88L24, covering regmap setup, DAI ops, DAPM graph, jack/button IRQ handling, FLL/sysclk programming, suspend/resume, DMI quirks, and component registration.
- Important symbols/config: `nau8824_reg_defaults`, reg access predicates, ALSA controls/enums, `nau8824_dapm_widgets/routes`, `nau8824_hw_params`, `nau8824_set_fmt`, `nau8824_set_tdm_slot`, `nau8824_calc_fll_param`, `nau8824_config_sysclk`, exported `nau8824_enable_jack_detect()` and `nau8824_components()`, device properties under `nuvoton,*`, ACPI/OF/I2C IDs, module param `quirk`.
- Dependencies/integration: relies on `nau8824.h` bit definitions/structs, Linux `regmap`, `clk`, `DMI`, `device_property_*`, threaded IRQ, and ALSA SoC core; integrates with machine drivers through DAI sysclk/pll APIs plus optional jack object and board properties.
- Risks/study notes: semaphore use ignores some acquire return values and is used across playback/jack paths; clock source recovery logic is stateful and easy to regress; headset detection mixes DAPM pin forcing, delayed work, and IRQ mode switching; mono-speaker / active-high behavior is partly hidden behind DMI quirks and `nau8824_components()` string output.

## `sources/bpf-next/sound/soc/codecs/nau8824.h`
- Purpose: hardware contract header for NAU8824 register addresses, bitfields, clock source enums, driver-private structs, and exported APIs.
- Important symbols/config: all `NAU8824_REG_*` constants, bit masks for FLL/I2S/TDM/jack/SAR/analog blocks, `struct nau8824`, `struct nau8824_fll`, `struct nau8824_fll_attr`, `struct nau8824_osr_attr`, exported `nau8824_enable_jack_detect()` and `nau8824_components()`.
- Dependencies/integration: consumed directly by `nau8824.c`; its struct fields define persisted runtime state for IRQ, jack detect, clocking, and DT/ACPI property defaults.
- Risks/study notes: many masks are reused in subtle clock/jack flows, so bitfield correctness is critical; the header embeds policy-significant limits like register width, max register, and enum ordinals that must stay in sync with regmap and users.

## `sources/bpf-next/sound/soc/codecs/nau8825.c`
- Purpose: richer ASoC codec driver for NAU8825/NAU8825C with playback/capture, jack/button detection, headset-type detection, crosstalk suppression workflow, BIQ coefficient IO, clock/FLL control, and revision-specific patching.
- Important symbols/config: `nau8825_reg_defaults`, `nau8825_regmap_patch`, xtalk helpers (`nau8825_xtalk_*`), reg access predicates, DAPM graph, DAI ops (`hw_params`, `set_fmt`, `set_tdm_slot`), FLL path (`nau8825_calc_fll_param`, `nau8825_fll_apply`, `nau8825_set_pll`), clock preparation helpers, exported `nau8825_enable_jack_detect()`, device properties under `nuvoton,*`.
- Dependencies/integration: depends on `nau8825.h`, regmap, optional `mclk`, IRQ thread, workqueue, ALSA jack reporting, and machine driver sysclk/pll hooks; supports OF/ACPI/I2C probing and differentiates silicon revisions using `NAU8825_SOFTWARE_ID_*`.
- Risks/study notes: this file is state-machine heavy; xtalk detection temporarily repurposes clocks, DAC/ADC power, and jack report timing, so concurrency with playback is the main correctness risk; manual/auto jack-detect transitions, high-impedance fallback, and revision-dependent DAC power semantics deserve close review before modification.

## `sources/bpf-next/sound/soc/codecs/nau8825.h`
- Purpose: register/bits/struct definition header for NAU8825 family, including jack-detect, FLL, BIQ, IMM/xtalk, analog power, and driver-private state.
- Important symbols/config: `NAU8825_REG_*` map, masks for IRQs/TDM/I2S/IMM/class-G, software ID constants, clock and xtalk state enums, `struct nau8825` fields for runtime synchronization and property-backed configuration, exported `nau8825_enable_jack_detect()`.
- Dependencies/integration: shared only with `nau8825.c`; it encodes revision handling, property interpretation, and the xtalk state machine layout.
- Risks/study notes: some fields are behaviorally loaded (`xtalk_state`, `xtalk_protect`, `imp_rms`, `mclk_freq`); mask/shift consistency is especially important because the C file directly combines these macros in many update-bits sequences.

## `sources/bpf-next/sound/soc/codecs/ntp8835.c`
- Purpose: ASoC amplifier driver for NTP8835/NTP8835C, with reset sequencing, MCLK-format programming, suspend/resume sound-off/on sequences, simple playback controls, and firmware download through `ntpfw`.
- Important symbols/config: local register map for input/GSA/MCLK/mute/PWM/volume registers, `ntp8835_sound_on/off`, `ntp8835_load_firmware()`, DAI ops `ntp8835_hw_params` and `ntp8835_set_fmt`, `ntp8835_set_component_sysclk()`, 8-bit regmap, firmware name/magic `eq_8835.bin` / `0x38383335`.
- Dependencies/integration: depends on `ntpfw.h`, `reset_control`, enabled `mclk`, I2C regmap, and ALSA component/DAI registration; OF compatible is `neofidelity,ntp8835`.
- Risks/study notes: driver assumes firmware is optional but operationally important; `mclk_rate` must be set through component `set_sysclk` before `hw_params`; resume ordering writes bypassed registers before cache sync, so register-cache interactions and reset timing are key audit points.

## `sources/bpf-next/sound/soc/codecs/ntp8918.c`
- Purpose: ASoC amplifier driver for NTP8918 with BCK-driven clock selection, reset sequencing, firmware download, basic volume/mute, and playback-only DAI setup.
- Important symbols/config: format/GSA register definitions, `ntp8918_sound_on/off`, `ntp8918_load_firmware()`, `ntp8918_hw_params()` mapping BCLK to `MCF`, `ntp8918_set_fmt()`, `ntp8918_digital_mute()`, firmware name/magic `eq_8918.bin` / `0x38393138`.
- Dependencies/integration: uses `ntpfw.h`, reset control, enabled `bck` clock instead of `mclk`, I2C regmap, and simple DAPM outputs; OF compatible `neofidelity,ntp8918`.
- Risks/study notes: supported rates are narrow and `hw_params` hard-codes accepted BCLKs; like NTP8835, resume relies on bypass writes plus later cache sync; format support is limited to I2S/left/right-justified with no master-mode path exposed.

## `sources/bpf-next/sound/soc/codecs/ntpfw.c`
- Purpose: shared firmware loader for Neofidelity devices, validating a simple binary container and sending raw chunks over I2C.
- Important symbols/config: packed `ntpfw_header` and `ntpfw_chunk`, `ntpfw_verify()`, `ntpfw_verify_chunk()`, `ntpfw_send_chunk()`, exported `ntpfw_load()`; chunk `step` must be `2` or `5`, header magic is caller-supplied.
- Dependencies/integration: used by `ntp8835.c` and `ntp8918.c`; depends on `request_firmware`, big-endian helpers, and plain `i2c_master_send`.
- Risks/study notes: no higher-level transactional rollback, checksum, or device-ID verification beyond magic; malformed lengths are checked, but each chunk is just streamed byte groups, so firmware format compatibility is an ABI between vendor blobs and this helper.

## `sources/bpf-next/sound/soc/codecs/ntpfw.h`
- Purpose: tiny public header exposing the firmware loader API.
- Important symbols/config: declaration of `ntpfw_load(struct i2c_client *, const char *name, const u32 magic)`.
- Dependencies/integration: intended for Neofidelity codec/amplifier drivers; includes `<linux/i2c.h>` and `<linux/firmware.h>`.
- Risks/study notes: the `magic` argument is part of the firmware ABI boundary; otherwise this header is intentionally minimal.

## `sources/bpf-next/sound/soc/codecs/pcm1681.c`
- Purpose: ASoC I2C DAC driver for PCM1681 with 8-channel playback, attenuation controls, deemphasis control, mute, and serial-format setup.
- Important symbols/config: register defaults and accessibility helpers, `struct pcm1681_private`, `pcm1681_set_deemph()`, DAI ops `pcm1681_set_dai_fmt()`, `pcm1681_hw_params()`, `pcm1681_mute()`, TLV channel volume controls, DAPM outputs `VOUT1..VOUT8`.
- Dependencies/integration: pure regmap/I2C/ASoC component with OF compatible `ti,pcm1681`; the driver stores requested DAI format and sample rate to derive deemphasis programming.
- Risks/study notes: only slave clocking is accepted; supported PCM formats/rates are explicit and narrower than “continuous” codecs; deemphasis behavior depends on a small hard-coded rate table and silently disables if rate is unsupported.

## `sources/bpf-next/sound/soc/codecs/pcm1754.c`
- Purpose: minimal platform-driver ASoC DAC wrapper for PCM1754 using GPIOs, not regmap, to control mute and serial format mode.
- Important symbols/config: `struct pcm1754_priv`, `pcm1754_set_dai_fmt()`, `pcm1754_hw_params()` mapping DAI format/width to a `format` GPIO level, `pcm1754_mute_stream()`, DAPM regulator supply `VCC`, outputs `VOUTL/VOUTR`.
- Dependencies/integration: depends on optional `mute` and `format` GPIOs plus regulator-backed DAPM supply; OF compatible `ti,pcm1754`.
- Risks/study notes: hardware control surface is tiny, so machine description correctness matters; unsupported widths/formats fail at `hw_params`; absence of clock constraints means rate acceptance is broad in software but may exceed real-board limits.

## `sources/bpf-next/sound/soc/codecs/pcm1789-i2c.c`
- Purpose: thin I2C transport wrapper for the shared PCM1789 codec logic.
- Important symbols/config: creates regmap with `pcm1789_regmap_config`, delegates lifecycle to `pcm1789_common_init()` / `pcm1789_common_exit()`, exposes OF/I2C IDs.
- Dependencies/integration: entirely dependent on `pcm1789.h`/`pcm1789.c`; integration point is transport-specific probe/remove only.
- Risks/study notes: behavior and bugs mostly live in the common file; transport wrapper risk is low unless regmap configuration or teardown ordering changes.

## `sources/bpf-next/sound/soc/codecs/pcm1789.c`
- Purpose: core ASoC driver for PCM1789 DAC, with regmap-backed format selection, mute, trigger-time desynchronization recovery, volume controls, reset GPIO handling, and shared component registration.
- Important symbols/config: register defaults/access helpers, `pcm1789_hw_params()` format mapping, `pcm1789_mute()`, `pcm1789_trigger()` scheduling `pcm1789_work_queue()` to clear `SRET`, exported `pcm1789_regmap_config`, `pcm1789_common_init()`, `pcm1789_common_exit()`.
- Dependencies/integration: shared by I2C wrapper via exported symbols; uses optional `reset` GPIO and a workqueue to perform post-start software reset sequencing.
- Risks/study notes: trigger-based delayed reset is unusual and likely silicon-workaround-driven; format support is explicit by width and interface mode; component state is simple, but async work means teardown must flush correctly, which `common_exit()` does.

## `sources/bpf-next/sound/soc/codecs/pcm1789.h`
- Purpose: shared header for PCM1789 transport wrappers.
- Important symbols/config: `PCM1789_FORMATS`, exported `pcm1789_regmap_config`, `pcm1789_common_init()`, `pcm1789_common_exit()`.
- Dependencies/integration: used by `pcm1789.c` and `pcm1789-i2c.c` to share the regmap contract and common initialization path.
- Risks/study notes: small but ABI-relevant because transport drivers rely on exported symbols and the exact format mask.

## `sources/bpf-next/sound/soc/codecs/pcm179x-i2c.c`
- Purpose: thin I2C transport for PCM179x family shared codec logic.
- Important symbols/config: builds regmap with `pcm179x_regmap_config`, then calls `pcm179x_common_init()`, with OF compatible `ti,pcm1792a`.
- Dependencies/integration: all meaningful codec behavior lives in `pcm179x.c`; this file only binds the I2C transport.
- Risks/study notes: low complexity; future issues will typically stem from common code or device-tree binding assumptions rather than this wrapper.

## `sources/bpf-next/sound/soc/codecs/pcm179x-spi.c`
- Purpose: SPI transport wrapper for the same PCM179x shared codec logic.
- Important symbols/config: uses `devm_regmap_init_spi()`, then `pcm179x_common_init()`, with SPI IDs `pcm1792a`/`pcm179x`.
- Dependencies/integration: pairs with `pcm179x.c`/`pcm179x.h`; transport-specific only.
- Risks/study notes: similar to the I2C wrapper, with minimal local logic; transport/regmap width must remain consistent with the common register definitions.

## `sources/bpf-next/sound/soc/codecs/pcm179x.c`
- Purpose: shared ASoC codec implementation for PCM179x DACs, providing regmap-backed format selection, mute, volume/filter/invert controls, and common component registration for both I2C and SPI transports.
- Important symbols/config: register defaults/access helpers, `pcm179x_hw_params()` mapping I2S/right-justified plus word widths to `FMT_CONTROL`, `PCM179X_ATLD_ENABLE`, `pcm179x_mute()`, exported `pcm179x_regmap_config`, `pcm179x_common_init()`, DAPM outputs `IOUTL+/−`, `IOUTR+/−`.
- Dependencies/integration: reused by both transport wrappers; no reset GPIO or clock handling here, so integration burden is mostly on machine/board wiring and control bus selection.
- Risks/study notes: only I2S and right-justified are supported in visible code; naming mixes “PCM179X” and `PCM1792A_FORMATS`, so family coverage is broader than the symbols suggest but still register-compatible by assumption.

## `sources/bpf-next/sound/soc/codecs/pcm179x.h`
- Purpose: shared header for PCM179x common logic and transport wrappers.
- Important symbols/config: `PCM1792A_FORMATS`, exported `pcm179x_regmap_config`, `pcm179x_common_init()`.
- Dependencies/integration: consumed by both transport wrappers and the shared implementation file.
- Risks/study notes: header is intentionally small; the main thing to track is that transport drivers assume this common init path is sufficient for every supported variant.

## `sources/bpf-next/sound/soc/codecs/pcm186x-i2c.c`
- Purpose: I2C transport/probe file for PCM1862/63/64/65 ADC family, selecting variant type from match data and delegating to shared core logic.
- Important symbols/config: OF/I2C ID tables carry `enum pcm186x_type` in `.data`/driver data; probe creates regmap with `pcm186x_regmap` and calls `pcm186x_probe(&i2c->dev, type, irq, regmap)`.
- Dependencies/integration: entirely dependent on unavailable `pcm186x.h` shared core; this file’s visible role is bus binding and variant dispatch.
- Risks/study notes: since the actual codec behavior is elsewhere, the main visible contract is correct type propagation from firmware/ID tables and passing through `i2c->irq`; analysis of audio behavior requires the missing shared core.
