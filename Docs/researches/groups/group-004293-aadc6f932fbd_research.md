## `sources/bpf-next/sound/soc/codecs/max98373-sdw.c`
Purpose: SoundWire transport/bus-facing driver for MAX98373. It builds the SDW regmap, describes SDW source/sink ports, initializes the device after attach, and bridges ASoC DAI operations onto SoundWire stream setup.

Important symbols/configuration:
- `max98373_sdw_cache_reg` selects feedback/readback registers cached across suspend so userspace can still read plausible values while the codec is powered down.
- `max98373_reg`, `max98373_readable_register()`, `max98373_volatile_reg()`, and `max98373_sdw_regmap` define the 32-bit-address/8-bit-value SoundWire regmap and cache policy.
- PM flow is centered on `max98373_suspend()`/`max98373_resume()`, with `first_hw_init`, `hw_init`, and `slave->unattach_request` gating re-sync and attach-time recovery.
- `max98373_read_prop()` exposes one SDW sink port (`DP1`) and one source port (`DP3`), both with simple channel prepare state machines.

Dependencies/integration:
- Depends on common codec logic and state in `max98373.c`/`max98373.h`, especially `max98373_reset()`, `max98373_slot_config()`, and exported component driver `soc_codec_dev_max98373_sdw`.
- Uses SoundWire core APIs (`sdw_stream_add_slave`, `snd_sdw_params_to_config`, `devm_regmap_init_sdw`) and ALSA SoC DAI hooks.
- Device match tables support OF, ACPI, and SDW enumeration.

Integration role:
- `max98373_io_init()` performs the actual SDW-mode programming: audio interface mode, ADC enable, SW clock, sample rate defaults, slot routing, mono mix, DC blockers, interleave option, speaker enable, and BDE/limiter enable.
- `max98373_sdw_dai_hw_params()` maps ALSA params to SDW stream/port configs and mirrors channel width/rate into codec registers.
- `max98373_update_status()` only runs hardware init when the slave transitions to `SDW_SLAVE_ATTACHED`.

Risks:
- `max98373_sdw_set_tdm_slot()` records `rx_mask`/`slot` but ignores `slot_width`; correctness relies on later `hw_params` programming.
- Clock setup falls back silently to register value `0x5` when unsupported, after only logging an error.
- Resume path depends on SoundWire attach completion timing and can fail hard on timeout.

Study notes:
- Compare `max98373_io_init()` against `max98373_probe()` in the common file: much of the default programming is duplicated, but the SDW path adds bus-specific sequencing and runtime PM handling.
- Capture path is hardcoded to IV feedback on port 3 with `ch_count = 2`.

## `sources/bpf-next/sound/soc/codecs/max98373-sdw.h`
Purpose: SoundWire-only register address header for MAX98373 control port and data port register blocks.

Important symbols/configuration:
- Defines SCP register range `0x0040`-`0x0070`.
- Defines Data Port 1 and 3 init/control registers plus bank 0/bank 1 channel/sample/offset/HCTRL blocks.
- Separates SDW datapath register naming from the generic codec register map in `max98373.h`.

Dependencies/integration:
- Included by `max98373-sdw.c` and includes `max98373.h` for shared codec register definitions and private state.
- No logic; purely ABI-like register naming for SDW-specific access.

Risks:
- Two macros share the name pattern `MAX98373_R0060_SCP_FRAME_CTLR` and `MAX98373_R0070_SCP_FRAME_CTLR`; the naming mirrors hardware but is easy to confuse in reviews.
- Any mismatch with datasheet bank/register layout would corrupt SDW regmap defaults and readable/volatile ranges.

Study notes:
- This header is the SDW extension layer; everything here is transport-specific, while DSP/amp/ADC registers remain in the common header.

## `sources/bpf-next/sound/soc/codecs/max98373.c`
Purpose: Common MAX98373 codec component logic shared across bus variants. It defines ALSA controls, DAPM graph, reset/slot configuration helpers, and separate component probe entry points for non-SDW and SDW registration.

Important symbols/configuration:
- `max98373_dac_event()` toggles `GLOBAL_SHDN` on DAPM power transitions and clears `tdm_mode` on shutdown.
- Large `max98373_snd_controls[]` exposes amp, DHT, limiter, BDE, ADC, and feedback controls via ALSA mixer APIs, using TLV ranges and enum tables.
- `max98373_feedback_get()` returns cached feedback values while bias is off, matching the SDW suspend cache design.
- `soc_codec_dev_max98373` and `soc_codec_dev_max98373_sdw` share controls/routes but differ in `.probe`: direct init vs runtime-PM resume-only for SDW.

Dependencies/integration:
- Consumes register/mask definitions and `struct max98373_priv` from `max98373.h`.
- Exports `max98373_reset()` and `max98373_slot_config()` for the SDW transport file.
- Uses generic device properties `maxim,vmon-slot-no`, `maxim,imon-slot-no`, `maxim,spkfb-slot-no`, and optional reset GPIO.

Integration role:
- `max98373_probe()` programs default TX Hi-Z masks, mono mix, DC blockers, slot routing, auto-restart, interleave mode, and speaker enable for non-SDW bring-up.
- `max98373_slot_config()` parses slot properties and also performs optional hardware reset cycling through GPIO.

Risks:
- Two controls, `"Digital Vol Sel Switch"` and `"Volume Location Switch"`, point at the same bit; user-visible duplication may be intentional or accidental.
- `max98373_slot_config()` mutates hardware reset state during property parsing, so it is more than a pure config helper.
- SDW and non-SDW init sequences are similar but not identical: non-SDW enables auto-restart by default; SDW init enables BDE/limiter explicitly instead.

Study notes:
- The file is mostly codec-facing policy; bus-specific probe/attach behavior lives elsewhere.
- The cached-feedback design only works if transport code populates `cache` and `cache_num`.

## `sources/bpf-next/sound/soc/codecs/max98373.h`
Purpose: Shared register map, bitfield definitions, private driver state, and exported helper declarations for MAX98373.

Important symbols/configuration:
- Defines register space `0x2000`-`0x21FF` for amp/DSP/ADC/BDE/DHT/limiter/global enable.
- Bitfields cover PCM source routing, PCM format/channel size, sample-rate setup, amp gain, DSP features, DHT, limiter, auto-restart, and reset/global-enable bits.
- `struct max98373_priv` holds regmap, reset GPIO, slot assignments, interleave/TDM state, cached feedback registers, and SoundWire-specific members (`slave`, `hw_init`, `first_hw_init`, `slot`, `rx_mask`).

Dependencies/integration:
- Shared by both common and SDW transport code.
- Declares exported component drivers and helper functions used cross-file.

Risks:
- The private struct mixes generic codec state and SoundWire transport state, so bus variants must be careful to initialize only the fields they actually use.
- Header encodes hardware semantics directly; incorrect shifts/masks would propagate across controls, DAI setup, and init.

Study notes:
- This file is the contract between `max98373.c` and `max98373-sdw.c`; most visible behavior is driven by these masks and the shape of `max98373_priv`.

## `sources/bpf-next/sound/soc/codecs/max98388.c`
Purpose: I2C ASoC codec driver for MAX98388. It owns regmap defaults, ALSA controls, DAPM widgets/routes, PCM/TDM format programming, reset/probe logic, and PM suspend/resume.

Important symbols/configuration:
- `max98388_reg` and `max98388_regmap` define the cached register model for a 16-bit-address device.
- `max98388_probe()` sets default PCM RX source, DC blockers, IV routing, TX slots, auto-restart, optional interleave mode, and speaker enable.
- DAI setup is split between `max98388_dai_set_fmt()`, `max98388_dai_hw_params()`, `max98388_set_clock()`, and `max98388_dai_tdm_slot()`.
- Control surface is broad: thermal thresholds, ALC, speaker monitor, edge rate, SSM modulation, dither/DC blocker, and playback volume.

Dependencies/integration:
- Depends on `max98388.h` for register definitions and private struct layout.
- Integrates as an I2C codec with OF/ACPI matching, `devm_snd_soc_register_component`, and standard ASoC DAI/component registration.

Integration role:
- Handles both normal PCM and explicit TDM slot mapping. `max98388_dai_tdm_slot()` updates BCLK, channel size, RX slot sources, and TX feedback slot registers.
- PM suspend/resume uses regcache plus full software reset before sync.

Risks:
- `max98388_dai_tdm_slot()` uses `regmap_update_bits(..., addr, bits, bits)` for TX slot programming; `bits` is used as both mask and value, which looks suspicious for bit selection and is worth re-checking.
- Channel-size changes while `GLOBAL_EN` is active force a temporary disable/reenable cycle; sequencing bugs could pop audio.
- Property helper is named `max98388_read_deveice_property`, suggesting low review polish.

Study notes:
- Compared with MAX98373, this is a pure I2C codec driver with no transport split.
- Interleave mode affects IV sample-rate programming: rates above 16 kHz are remapped by subtracting 3.

## `sources/bpf-next/sound/soc/codecs/max98388.h`
Purpose: Register definitions, bitfields, and `struct max98388_priv` for the MAX98388 driver.

Important symbols/configuration:
- Defines register space `0x2000`-`0x22FF`.
- Captures PCM format, clock, sample-rate, speaker-config, IV DSP, ALC, speaker monitor, and auto-restart fields.
- `struct max98388_priv` stores regmap, reset GPIO, slot configuration, interleave flag, channel size, and TDM mode.

Dependencies/integration:
- Consumed exclusively by `max98388.c` in the provided subset.
- Serves as the single source of truth for mixer/DAI bit masks.

Risks:
- Several comment labels reference older register names/patterns from sibling drivers, so readers need to trust macro values rather than comments.
- `spkfb_slot` exists in the struct but is not visibly used in the implementation shown.

Study notes:
- This header is leaner than the MAX98390/MAX98396 headers because MAX98388 lacks the very large DSM/BPE register space.

## `sources/bpf-next/sound/soc/codecs/max98390.c`
Purpose: I2C ASoC codec driver for MAX98390 with integrated DSM firmware parameter loading, calibration controls, brownout/env-track defaults, and conventional PCM/TDM playback setup.

Important symbols/configuration:
- `max98390_reg_defaults` is extensive and covers not just core codec registers but a very large DSM/DSP address space.
- `max98390_dsm_init()` loads a firmware blob (`dsm_param_<vendor>_<product>.bin`, fallback names included), validates payload metadata, bulk-writes parameters into the DSP address range, and enables DSP global state.
- Mixer controls include basic volume plus DSM calibration and thermal speaker-model parameters via custom get/put hooks.
- `max98390_init_regs()` programs clock/data monitor, power gate, env-track/boost settings, and TX slot enable masks for voltage/current monitoring.

Dependencies/integration:
- Depends on `max98390.h` for the large register ABI and private state.
- Uses DMI, firmware loading, I2C, regmap, and standard ASoC component/DAI registration.
- Device properties: `maxim,temperature_calib`, `maxim,r0_calib`, `maxim,dsm_param_name`, `maxim,vmon-slot-no`, `maxim,imon-slot-no`, plus optional reset GPIO.

Integration role:
- `max98390_probe()` performs software reset, base register init, DSM parameter load, then writes optional calibration values into DSM thermal-protection registers.
- DAI path supports clock-provider mode (`provider` + `sysclk`), PCM/TDM format selection, BCLK ratio programming, and slot Hi-Z/rx-mask programming.

Risks:
- `max98390_dsm_init()` ignores the return value of `max98390_dsm_init(component)` in probe; failed DSM firmware loading does not abort probe in the visible code path.
- Firmware selection depends on raw DMI strings in filenames, which can be fragile.
- Calibration put handler temporarily powers the codec up under DAPM mutex; this is correct-looking but high-impact if sequencing or readback assumptions are wrong.

Study notes:
- This file is notably more DSP/firmware-driven than the smaller Maxim/ADI codecs nearby.
- Playback-only DAPM is visible here; capture is declared in DAI capabilities but not modeled in the shown DAPM graph.

## `sources/bpf-next/sound/soc/codecs/max98390.h`
Purpose: Large hardware ABI header for MAX98390, including core registers, huge DSM parameter/readback address space, bitfields, firmware payload constraints, and private state.

Important symbols/configuration:
- Core codec registers run from `0x2000`; DSM/DSP-related pages extend through `0x24FF`.
- `MAX98390_DSM_PAYLOAD_OFFSET`, `MAX98390_DSM_PARAM_MAX_SIZE`, and `MAX98390_DSM_PARAM_MIN_SIZE` define firmware blob validation rules used by `max98390_dsm_init()`.
- PCM/clock/boost/global-enable masks feed all DAI programming and mixer controls.
- `struct max98390_priv` stores regmap, `sysclk`, provider/tdm flags, monitor slots, calibration values, and DSM parameter filename override.

Dependencies/integration:
- Used by `max98390.c` only in the provided subset.
- Provides the numeric ABI for regmap defaults, firmware bulk writes, and DSM user controls.

Risks:
- The header is dense and mixes many functional areas; mistakes in a single macro can affect firmware loading, calibration, or runtime audio setup.
- `provider` and `tdm_mode` are `unsigned int` rather than `bool`, which is harmless but reflects looser state typing.

Study notes:
- The DSM region definitions are a major part of the driver contract; understanding calibration and firmware paths starts here.

## `sources/bpf-next/sound/soc/codecs/max98396.c`
Purpose: Shared I2C ASoC driver for two closely related codecs, MAX98396 and MAX98397. It handles power supplies, regmap variants, PCM/TDM configuration, protection/monitoring controls, ADC readback, and per-device register differences.

Important symbols/configuration:
- Two default tables and two regmap configs (`max98396_reg`/`max98397_reg`, `max98396_regmap`/`max98397_regmap`) reflect part-specific register layout and reset defaults.
- `max98396_pcm_configs[]` is the key transport rule table: it maps slot counts/widths to valid BCLK `bsel` values and max sample rates, used for both PCM-derived and TDM-derived configuration.
- `max98396_dai_set_fmt()`, `max98396_dai_hw_params()`, and `max98396_dai_tdm_slot()` carefully disable `GLOBAL_EN` before format/rate/clock changes when needed, then restore it.
- `max98396_probe()` is the main policy block: reset, RX mix defaults, supply-selection policy, DC blockers, IV source enable, bypass source, slot routing, interleave mode, auto-restart, data-monitor configuration, and default PCM RX enable.

Dependencies/integration:
- Depends on `max98396.h` for the very large register/mask set, device ID enum, and supply/property layout.
- Integrates with regulator framework heavily: core bulk supplies plus optional `pvdd` and `vbat`, with devm cleanup actions.
- OF/ACPI/I2C tables distinguish MAX98396 vs MAX98397 via `driver_data`.

Integration role:
- One codebase serves two devices, switching on `device_id` for register differences in readable/volatile maps, ADC readback address translation, RX source programming, and TX Hi-Z register locations.
- Capture path exposes VMON/IMON through DAPM and readback ADC controls.

Risks:
- Macro usage around `MAX98396_PCM_DMIX_CH1_SHIFT`/`MAX98396_PCM_DMIX_CH1_SRC_MASK` is suspicious: the “shift” macro is defined as a bitmask expression, then reused as a shift amount in `rx_mask << MAX98396_PCM_DMIX_CH1_SHIFT`.
- DMON magnitude threshold programming updates `MAX98396_DMON_STUCK_THRESH_MASK` instead of the magnitude mask in the visible code, which looks like a likely bug.
- The property name for interleave mode is `adi,interleave_mode`, unlike sibling drivers’ hyphenated naming; this inconsistency matters for firmware/device-tree authors.

Study notes:
- This is the most infrastructure-heavy file in the set: it combines codec policy, bus registration, power-domain handling, and dual-chip support.
- The PCM config table is the central artifact to study for transport constraints.

## `sources/bpf-next/sound/soc/codecs/max98396.h`
Purpose: Register/mask definitions and private state for MAX98396/MAX98397, including device-specific register aliases and power-supply metadata.

Important symbols/configuration:
- Defines MAX98396 core space up to `0x21FF` plus MAX98397-specific alternate registers up to `0x22FF`.
- `GET_REG_ADDR_REV_ID(x)` abstracts the revision-ID register by `device_id`.
- Encodes PCM mode/clock/sample-rate bits, data-monitor thresholds/durations, speaker DSP toggles, IV path options, and auto-restart bits.
- `struct max98396_priv` contains regmap, reset GPIO, regulator handles, slot assignments, data-monitor options, interleave/TDM state, max TDM sample rate, and part ID.

Dependencies/integration:
- Shared solely with `max98396.c` in the visible subset.
- Supplies both register ABI and driver state layout for dual-part handling.

Risks:
- Some macros appear malformed or misleading, notably `MAX98396_PCM_DMIX_CH1_SHIFT` being defined as a masked value rather than a literal shift count.
- Since MAX98396 and MAX98397 share one private struct, every device-specific path depends on correct `device_id` branching.

Study notes:
- This header is the key map for understanding why the `.c` file branches so often on `device_id`.
- Supply count and regulator members make it clear this codec has stricter power integration requirements than the older Maxim parts here.

## `sources/bpf-next/sound/soc/codecs/max9850.c`
Purpose: Small, older I2C ASoC codec driver for MAX9850 headphone/output hardware. It provides a straightforward regmap-backed codec with simple volume/mode controls and DAPM graph.

Important symbols/configuration:
- `max9850_regmap` is 8-bit/8-bit with only status registers treated as volatile.
- `max9850_hw_params()` derives LRCLK divider registers from `sysclk`, sample rate, and an internal scale factor read from `MAX9850_CLOCK`; it also sets audio word length.
- `max9850_set_dai_sysclk()` maps MCLK ranges to internal divider settings by writing `MAX9850_CLOCK`.
- `max9850_set_dai_fmt()` handles clock master/slave, I2S/right-justified/left-justified format, and inversion flags.

Dependencies/integration:
- Uses `max9850.h` for register addresses and digital-audio mode bits.
- Registers a single playback DAI and simple component with DAPM routes for DAC, line input, charge pumps, headphone PGA, and outputs.

Integration role:
- `max9850_probe()` applies default zero-detect and slew-rate settings.
- Bias transition handler syncs regcache when returning from OFF to STANDBY.

Risks:
- No explicit readable-register filter, so regmap trust is broad.
- `max9850_hw_params()` depends on prior valid `sysclk` programming; otherwise it returns `-EINVAL`.
- Capture is absent; this is a much narrower codec surface than the later smart-amp parts.

Study notes:
- This file is useful as the minimal baseline in the set: classic ASoC codec structure without runtime PM, firmware, regulators, or smart-amp protections.

## `sources/bpf-next/sound/soc/codecs/max9850.h`
Purpose: Minimal register/mask header for MAX9850.

Important symbols/configuration:
- Defines the full small register set from status through digital-audio config.
- `MAX9850_MASTER`, `MAX9850_INV`, `MAX9850_BCINV`, `MAX9850_DLY`, and `MAX9850_RTJ` are the core DAI-format bits.
- `MAX9850_CACHEREGNUM` documents the small register count.

Dependencies/integration:
- Used by `max9850.c` only in the provided subset.
- Acts as the hardware ABI for the simple DAI and control code.

Risks:
- Sparse comments mean interpretation relies on datasheet naming and calling code.
- Because the register space is tiny, accidental misuse of a bitfield would have immediate behavior impact.

Study notes:
- Read together with `max9850_set_dai_fmt()` and `max9850_hw_params()` to understand the entire audio interface programming model.

## `sources/bpf-next/sound/soc/codecs/max98504.c`
Purpose: I2C ASoC driver for MAX98504 focused on speaker source selection, PCM/PDM slot/channel routing, regulator-managed power, and optional brownout configuration from DT.

Important symbols/configuration:
- `max98504_priv` tracks regulator supplies plus brownout tuning parameters and deferred `pcm_rx_channels`.
- Regmap config is 16-bit-address/8-bit-value with explicit readable/volatile filters; reset/global/flag-clear/watchdog registers are treated specially.
- `max98504_component_probe()` enables supplies, performs software reset, and optionally programs PVDD brownout registers based on parsed device-tree properties.
- DAI support is currently only exposed for `AIF2`/PDM in `max98504_dai[]`, though helper code still distinguishes PCM vs PDM IDs.

Dependencies/integration:
- Depends on `max98504.h` for registers and DAI IDs.
- Uses regulator bulk APIs and OF properties:
  - `maxim,brownout-threshold`
  - `maxim,brownout-attenuation`
  - `maxim,brownout-attack-hold-ms`
  - `maxim,brownout-timed-hold-ms`
  - `maxim,brownout-release-rate-ms`

Integration role:
- DAPM graph exposes analog input, PDM DAC path, PCM DAC path, speaker-source mux, and speaker output.
- `max98504_pcm_rx_ev()` lazily writes `PCM_RX_ENABLE` when the PCM DAC widget powers up.
- `set_tdm_slot` and `set_channel_map` program TX masks and measurement-source selection.

Risks:
- Comment says “TODO: Add the PCM interface definitions”; visible DAI registration only exposes the PDM interface, so PCM helper code may be unused/incomplete in this subset.
- Brownout parameters are written with minimal validation beyond field masking/byte truncation.
- Supply enable happens in component probe, not device probe, so codec power lifecycle is tied tightly to component registration/bias behavior.

Study notes:
- This driver is much more routing-oriented than smart-amp oriented.
- The split between PCM and PDM helper logic suggests either planned expansion or partial upstream support at this snapshot.

## `sources/bpf-next/sound/soc/codecs/max98504.h`
Purpose: Register and DAI ID header for MAX98504.

Important symbols/configuration:
- Defines interrupt/watchdog/brownout/PCM/PDM/speaker/global/reset register addresses.
- `MAX98504_DAI_ID_PCM` and `MAX98504_DAI_ID_PDM` back the runtime branching in slot/channel-map helpers.
- `MAX98504_MAX_REGISTER` uses the revision-ID space upper bound.

Dependencies/integration:
- Shared only with `max98504.c` in the visible subset.
- Provides the hardware ABI for routing and brownout programming.

Risks:
- No field masks are defined here; `.c` code often writes whole-register values directly, so register semantics are less self-documenting.
- Because the rev-ID register sits at `0x7fff`, regmap address space is wide even though most active registers are clustered much lower.

Study notes:
- Compared with the other headers, this one is sparse and leaves more of the policy encoded directly in the `.c` file.
