## `sources/bpf-next/sound/soc/codecs/ab8500-codec.c`
AB8500 ASoC codec implementation: wraps ABX500 register access in a regmap, exposes a very large DAPM graph for headset/earpiece/handsfree/vibra/mic/DMIC/ANC/sidetone paths, and registers two DAIs (`ab8500-codec-dai.0` playback, `.1` capture) limited by `AB8500_SUPPORTED_RATE/FMT`. Important logic is in `sid_status_control_{get,put}` for the sidetone FIR state machine, `ab8500_audio_setup_mics()` and `ab8500_codec_of_probe()` for DT/platform configuration, and `ab8500_codec_set_dai_fmt()/set_dai_tdm_slot()` for IF0 protocol/slot programming; study the DAPM routes as the real integration contract, and note risks around destructive sidetone reconfiguration, narrow format support, and heavy dependence on external AB8500 register semantics.

## `sources/bpf-next/sound/soc/codecs/ab8500-codec.h`
Register map and bitfield header for the AB8500 audio bank, plus the public stream constraints (`48 kHz`, `S16_LE`) and helper macros for slot mapping (`AB8500_ADSLOTSEL`, `AB8500_ADSLOTSELX_AD_OUT_TO_SLOT`, `AB8500_MASK_SLOT`). It is the ABI surface the `.c` file programs against; study the grouped register sections and masks first, since nearly all control names in the driver are thin wrappers over these definitions.

## `sources/bpf-next/sound/soc/codecs/ac97.c`
Generic SoC AC97 bridge: defines minimal DAPM endpoints, creates an AC97 bus/mixer in `ac97_soc_probe()`, and uses `ac97_prepare()` to program playback/capture sample rate via `snd_ac97_set_rate()`. Integration is intentionally thin and depends on external `soc_ac97_ops`; risk is that nearly all codec-specific behavior lives outside this file, so this is infrastructure rather than a feature-complete codec driver.

## `sources/bpf-next/sound/soc/codecs/ad1836.c`
SPI/regmap ASoC driver for AD1835/1836/1838-class codecs, with variant-dependent DAI definitions via `AD183X_DAI()`, fixed `48 kHz` support, and format handling limited to `DSP_A + IB_IF + provider`. `ad1836_probe()` writes hardware defaults, dynamically adds only the controls/widgets/routes needed for the detected variant, and `ad1836_hw_params()` pushes ADC/DAC word-length bits; study the variant table and dynamic control registration, and note the intentionally narrow bus-format support.

## `sources/bpf-next/sound/soc/codecs/ad1836.h`
Compact register/bit definition header for the AD1836 family, including one-based mute-bit helpers (`AD1836_MUTE_LEFT/RIGHT`) and word-length encodings shared by the driver. It is small but critical because the `.c` file depends on these layout assumptions when dynamically indexing DAC/ADC registers.

## `sources/bpf-next/sound/soc/codecs/ad193x-i2c.c`
I2C transport shim for the AD193x core: clones `ad193x_regmap_config`, forces `8-bit` reg/value widths, and forwards probe to `ad193x_probe()` with match data. Integration role is only bus adaptation; a study point is that there is no codec logic here, and correctness depends on the core plus match-data plumbing.

## `sources/bpf-next/sound/soc/codecs/ad193x-spi.c`
SPI transport shim for the AD193x core: sets `8-bit` values, `16-bit` registers, SPI read/write flag masks, and passes the enumerated device type to `ad193x_probe()`. The only local risk is transport-configuration mismatch, since all audio behavior is delegated to the shared core.

## `sources/bpf-next/sound/soc/codecs/ad193x.c`
Shared AD193x codec core: owns regmap, device type, and `sysclk`; provides DAC/ADC controls, conditional ADC DAPM, and DAI ops for mute, TDM slot count, format, sysclk, and hw params. Key integration points are `ad193x_has_adc()` gating a reduced DAI for DAC-only parts, `ad193x_set_dai_sysclk()`/`ad193x_hw_params()` coupling PLL input selection to runtime rate/width, and `ad193x_reg_default_init()` seeding the hardware; note that slot-count programming is coarse, ADC capture is limited to `48 kHz`, and some valid configurations are intentionally rejected.

## `sources/bpf-next/sound/soc/codecs/ad193x.h`
Public core header exporting `ad193x_probe()`, `ad193x_regmap_config`, device-type enum, sysclk IDs, and the register/bit definitions used by both bus wrappers and the core driver. This is the stable glue between transport files and codec logic.

## `sources/bpf-next/sound/soc/codecs/ad1980.c`
Obsolete AC97 codec driver with a local AC97 regmap, a large mixer control set, simple DAPM endpoints, and a reset path (`ad1980_reset()`) that retries after forcing 16-slot serial mode. `ad1980_soc_probe()` allocates the AC97 component, validates/reset-detects the codec, unmutes default paths, and powers multi-channel DACs via `AC97_EXTENDED_STATUS`; risks are explicit in the header comment: discontinued silicon, fixed `48 kHz`, and limited maintenance confidence.

## `sources/bpf-next/sound/soc/codecs/ad73311.c`
Very small platform codec wrapper for AD73311 exposing mono `8 kHz` playback/capture and only basic DAPM input/output topology. There is no register programming or control surface here, so its role is mostly machine-driver integration scaffolding.

## `sources/bpf-next/sound/soc/codecs/ad73311.h`
Raw control-word definitions for the AD73311 serial control interface (`CTRL_REG_[A-F]`, mode/divider/power/gain bits). The current `.c` file does not use them, so this header is mostly future/companion programming material rather than an active ABI in this subset.

## `sources/bpf-next/sound/soc/codecs/adau-utils.c`
Shared helper `adau_calc_pll_cfg()` computes the 5-byte ADAU PLL programming sequence from input/output clocks, handling integer and fractional ratios via `gcd()` reduction and rejecting out-of-range `r/n/m/div` values. This is reused by ADAU1372/1373 and is worth studying because PLL correctness is centralized here; callers must provide sane nonzero inputs when `freq_out` is nonzero.

## `sources/bpf-next/sound/soc/codecs/adau-utils.h`
Tiny public header exposing `adau_calc_pll_cfg()`. Its importance is architectural rather than textual: it is the shared contract for PLL setup across multiple ADAU codec drivers.

## `sources/bpf-next/sound/soc/codecs/adau1372-i2c.c`
I2C wrapper for ADAU1372: directly builds an I2C regmap from exported `adau1372_regmap_config` and calls `adau1372_probe()`. No codec logic lives here; it is transport-only glue.

## `sources/bpf-next/sound/soc/codecs/adau1372-spi.c`
SPI wrapper for ADAU1372: switches the chip into SPI mode with three dummy reads, applies a read-flag override, and then calls the shared probe. The mode-switch sequence is the only nontrivial local behavior and is an important bring-up detail.

## `sources/bpf-next/sound/soc/codecs/adau1372.c`
Full ADAU1372 codec core: very dense DAPM graph for ADC/DMIC/ASRC/serial routing/DAC/headphone paths, rich control surface, dynamic rate constraints, and power sequencing through `mclk`, optional `powerdown` GPIO, regcache gating, and optional PLL synthesis using `adau_calc_pll_cfg()`. Key study targets are `adau1372_set_power()`, `adau1372_set_tdm_slot()`, and `adau1372_hw_params()` because they bind transport format, slot geometry, allowable rates, and clock topology together; risks are configuration complexity, 8-bit-only slot masks, and the fact that powerdown GPIO resets hardware state and makes regcache correctness essential.

## `sources/bpf-next/sound/soc/codecs/adau1372.h`
Public header exporting `adau1372_probe()`, the shared regmap config, and the OF match table. It is the integration point used by both I2C and SPI front-ends.

## `sources/bpf-next/sound/soc/codecs/adau1373.c`
Large ADAU1373 codec driver with three DAIs, two PLLs, optional SRC per DAI, extensive analog/digital mixers, DRC/HPF/bass/3D controls, firmware-property parsing, and regcache-backed I2C probe/reset handling. Important symbols are `struct adau1373_dai`/`struct adau1373`, `adau1373_set_pll()` for dual DPLL/APLL programming, `adau1373_hw_params()` for SRC/divider decisions, and `adau1373_parse_fw()` for DT/property-controlled micbias, differential inputs, lineout mode, and DRC blobs; study the DAPM route graph carefully, and note risks around very stateful clocking plus property-driven behavior that is easy to misconfigure.

## `sources/bpf-next/sound/soc/codecs/adau1373.h`
Header containing only PLL source, PLL instance, and clock-source enums used by the core driver’s `set_pll()` and `set_sysclk()` hooks. Small file, but it defines the externally meaningful clock IDs.

## `sources/bpf-next/sound/soc/codecs/adau1701.c`
ADAU1701 SigmaDSP codec/processor driver with custom variable-width I2C regmap access, SigmaDSP safeload support, regulator/GPIO-managed reset, firmware loading via `sigmadsp`, and ASoC DAI/DAPM exposure for ADC/DAC endpoints. The crucial path is `adau1701_reset()`: PLL mode GPIOs may change, hardware is reset, firmware is deferred until the MCLK/LRCLK ratio is known, then DAC/DSP are reinitialized and cached registers replayed; risks are high coupling to external firmware (`adau1701.bin`), full reset/reload on clock-ratio changes, and custom register-IO semantics.

## `sources/bpf-next/sound/soc/codecs/adau1701.h`
Minimal public header defining the ADAU1701 sysclk source enum (`OSC` vs `MCLK`) used by the component `set_sysclk()` hook. It is small but part of the machine-driver-facing API.

## `sources/bpf-next/sound/soc/codecs/adau1761-i2c.c`
I2C front-end for the ADAU1361/1461/1761/1961 family: instantiates a `16-bit reg / 8-bit val` regmap, forwards variant ID to `adau1761_probe()`, and calls `adau17x1_remove()` on remove. This file is only transport/variant dispatch; the actual codec behavior is outside the provided subset.

## `sources/bpf-next/sound/soc/codecs/adau1761-spi.c`
SPI front-end for the same ADAU17x1 family: performs the three-read SPI-mode switch, builds a `24-bit reg / 8-bit val` regmap, passes variant ID into `adau1761_probe()`, and delegates teardown to `adau17x1_remove()`. Study note: the bus-specific mode-switch and register-width difference are the only visible implementation details here.
