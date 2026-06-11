## `sources/bpf-next/sound/soc/codecs/wsa883x.c`
Purpose: SoundWire ASoC codec driver for Qualcomm WSA883x speaker amplifier devices. It models a single playback DAI (`SPKR`), exposes mixer controls and DAPM speaker power events, initializes a large regmap-backed register space, and offers a hwmon temperature sensor path tied to speaker-protection logic.

Important symbols/configuration: `struct wsa883x_priv` holds regmap, SoundWire stream state, per-port enable/prepared bits, device mode, compensation offset, runtime power/temperature state, and reset/regulator handles. The file defines the whole register ABI in macros, `wsa883x_defaults` regcache defaults, `reg_init` post-reset tuning, and `wsa883x_regmap_config` with 32-bit register addresses and maple cache. Runtime behavior pivots on `wsa883x_init()`, `wsa883x_spkr_event()`, `wsa883x_hw_params()`, `wsa883x_digital_mute()`, and `wsa883x_get_temp()`.

Dependencies/integration: Depends on SoundWire slave registration, ASoC component/DAI APIs, regmap-over-SoundWire, runtime PM, regulator/reset/GPIO frameworks, and optional hwmon. Probe wires SoundWire sink port properties, reads optional `qcom,port-mapping`, deasserts reset/powerdown, creates regmap, registers hwmon, and registers the codec component. The DAI only supports playback, PDM SoundWire RX streams, 1 channel, and rates up to 352.8 kHz even though `WSA883X_RATES` also lists 384 kHz.

Risks: `wsa883x_init()` ignores the return value of `regmap_multi_reg_write()`, so failed hardware programming would still mark `hw_init = true`. Mode/port/comp-offset controls mutate cached software state and are only pushed on later events, so user control changes do not immediately touch hardware. Temperature reads intentionally ignore most intermediate regmap errors and rely on plausibility thresholds; that is pragmatic but can hide transport issues. `wsa883x_update_status()` only initializes when `slave->dev_num > 0`, so attach sequencing matters.

Study notes: Useful entry points are the probe path, SoundWire `update_status`, and `SND_SOC_DAPM_POST_PMU/PRE_PMD` handling. The device-mode switch mainly changes `CDC_PATH_MODE`, PWM frequency, and DRE delay. Port enable controls are software gates that decide which SoundWire ports are included in `sdw_stream_add_slave()` and whether compander offset is applied.

## `sources/bpf-next/sound/soc/codecs/wsa884x.c`
Purpose: Newer SoundWire ASoC codec driver for Qualcomm WSA884x speaker amplifiers. Compared with WSA883x it supports more SoundWire sink ports, two regulators, richer gain/PBR configuration, and similar speaker-event plus hwmon temperature plumbing.

Important symbols/configuration: `struct wsa884x_priv` tracks regmap, regulator bulk data, SoundWire stream state, device mode, temperature state, and reset GPIO/control. Register definitions are much richer and use `FIELD_PREP` masks/shifts consistently. `wsa884x_defaults` seeds the regcache, `wsa884x_reg_init` applies post-enumeration tuning, `wsa884x_set_gain_parameters()` derives compander/isense/vsense/min-gain settings from `dev_mode` and `COMP` port enable, and `wsa884x_spkr_post_pmu()` adjusts receiver/speaker tuning plus current-limit policy.

Dependencies/integration: Integrates with SoundWire, ASoC, regmap, bulk regulators, reset/GPIO, runtime PM, and hwmon. Probe gets `vdd-io` and `vdd-1p8`, optional reset or fallback `powerdown` GPIO, optional `qcom,port-mapping`, registers SoundWire sink capabilities for six ports, starts regmap in cache-only mode until enumeration, and registers component/hwmon. The DAI is playback-only, one channel, up to 384 kHz.

Risks: `wsa884x_init()` is `void` and ignores all regmap write failures; the driver can silently declare hardware initialized after failed transport or sync. Cache-only mode before SoundWire attach is correct for deferred enumeration, but misordered status transitions would leave software state stale. Temperature reading again prioritizes plausibility over strict I/O error handling. `wsa884x_spkr_post_pmu()` hardcodes several “sane” downstream-derived values rather than using board data, so analog tuning assumptions are fixed in-driver.

Study notes: The main deltas versus WSA883x are the extra ports (`PBR`, `CPS`), receiver/speaker gain model, current-limit behavior tied to `PBR` port enable, and variant-specific `ANA_WO_CTL_0` programming for WSA8845H. `wsa884x_update_status()` explicitly syncs regcache on `SDW_SLAVE_ATTACHED`, unlike the simpler 883x path.

## `sources/bpf-next/sound/soc/codecs/zl38060.c`
Purpose: SPI ASoC codec/processor driver for the Microsemi ZL38060 “Connected Home Audio Processor”. This driver intentionally supports a narrow operating profile: firmware loaded by host, DSP bypass, I2S CPU-facing interface in master mode, 12 MHz crystal clocking, and stereo DAC/mic passthrough.

Important symbols/configuration: `struct zl38_codec_priv` stores regmap, stream-in-use flags, and a GPIO chip exported from the device. Firmware flow is handled by `zl38_fw_enter_boot_mode()`, `zl38_fw_send_data()`, `zl38_fw_send_xaddr()`, `zl38_fw_issue_command()`, `zl38_fw_go()`, and `zl38_load_firmware()`, using Intel HEX firmware records via `request_ihex_firmware("zl38060.fw")`. `cp_config_stereo_bypass` programs the crosspoint switch for DAC passthrough and mono mic duplication to both capture channels. Custom `zl38_regmap_bus` translates Linux regmap accesses into the chip’s HBI-over-SPI framing.

Dependencies/integration: Uses SPI, regmap with custom raw read/write transport, ihex firmware loader, ASoC component/DAI, and gpiolib. Probe optionally toggles a reset GPIO, loads firmware, validates hardware/firmware revision against `FIRMWARE_MAJOR/MINOR`, registers 14 GPIOs backed by chip registers, programs bypass routing and crystal clock source, then registers a single symmetric DAI (`zl38060-tdma`) for 2-channel playback/capture at 8/16/48 kHz, S16_LE.

Risks: The driver assumes host-boot strapping and the exact external clocking/audio topology described in comments; unsupported board wiring likely fails silently or at runtime. `zl38_hw_params()` performs software reset on rate changes and forbids reconfiguration while the opposite stream is active, relying on symmetric bus behavior. Firmware handling is strict: missing firmware, malformed ihex records, or version mismatch abort probe. The duplicated `REG_HW_REV`/`REG_FW_PROD`/`REG_FW_REV` macros are harmless but indicate minor source hygiene issues.

Study notes: The most interesting part is the custom transport plus firmware bootstrap. Audio functionality is intentionally minimal: no mixer controls, no DSP features, no dynamic routing beyond the fixed `cp_config_stereo_bypass`. GPIO support exposes the processor’s internal GPIO block through standard gpiolib operations.

## `sources/bpf-next/sound/soc/dwc/Kconfig`
Purpose: Kconfig menu for Synopsys DesignWare I2S ASoC support.

Important symbols/configuration: `SND_DESIGNWARE_I2S` builds the core driver and selects `SND_SOC_GENERIC_DMAENGINE_PCM`; it depends on `HAVE_CLK`. `SND_DESIGNWARE_PCM` enables a PIO-based PCM extension layered on top of the I2S driver for hardware without DMA.

Dependencies/integration: The second option depends directly on the first, so `dwc-pcm.c` is only linked when the core DesignWare I2S driver is enabled. The help text makes clear that DMA is the normal path and PIO is an extension.

Risks: No DT/Kconfig guard here distinguishes DMA-capable from PIO-only hardware; enabling `SND_DESIGNWARE_PCM` broadly adds alternate runtime paths that the core driver must select correctly.

Study notes: This menu maps directly to `Makefile` composition: one core object always, optional PIO helper object.

## `sources/bpf-next/sound/soc/dwc/Makefile`
Purpose: Build rules for the DesignWare ASoC directory.

Important symbols/configuration: `designware_i2s.o` is a composite object built from `dwc-i2s.o`, with `dwc-pcm.o` conditionally added when `CONFIG_SND_DESIGNWARE_PCM` is enabled.

Dependencies/integration: Mirrors the Kconfig split between core controller logic and optional PIO PCM shim. Exported module name is `designware_i2s.o`, not one object per source file.

Risks: None in isolation; the interesting behavior is that PIO support is linked into the same final module, so runtime path selection happens in C, not by separate modules.

Study notes: When tracing symbols, expect `dw_pcm_*` helpers to live in the same linked module if `CONFIG_SND_DESIGNWARE_PCM=y/m`.

## `sources/bpf-next/sound/soc/dwc/dwc-i2s.c`
Purpose: Core ASoC CPU DAI driver for Synopsys DesignWare I2S controllers, supporting playback/capture, DMA or optional PIO, TDM slots, master/slave formats, runtime PM, and some StarFive JH7110-specific clock/reset setup.

Important symbols/configuration: `dw_i2s_dev` state lives in `local.h`; this file provides register accessors, IRQ handling, DMA enable/disable, stream start/stop, DAI ops (`hw_params`, `prepare`, `trigger`, `set_fmt`, `set_tdm_slot`), component suspend/resume, and probe/remove. Hardware capability discovery comes from `dw_configure_dai()` by reading `I2S_COMP_PARAM_*` registers and translating them into ALSA formats/rates/channels. JH7110 helpers (`jh7110_i2s_*`) configure clock trees and reset/syscon sequencing for master/slave TX/RX variants.

Dependencies/integration: Depends on clocks, resets, MMIO, optional syscon, runtime PM, dmaengine PCM, the optional local PIO PCM layer, and platform data or DT matching. Probe supports two configuration models: platform-data-driven (`dw_configure_dai_by_pd`) and DT/self-describing hardware (`dw_configure_dai_by_dt`). It registers one CPU DAI plus either a PIO PCM component (`dw_pcm_register`) when IRQ is present or a dmaengine PCM when using DMA.

Risks: `dev->active` is incremented/decremented in trigger paths with no explicit underflow guard; bad trigger sequencing could mis-handle controller shutdown. JH7110 paths special-case both clock setup and PCM registration, increasing platform-specific complexity. IRQ handler PIO comments note “only two channels supported”; broader multichannel hardware is configured elsewhere, so PIO mode is more limited than DMA mode. In `dw_configure_dai_by_pd()` and `dw_configure_dai_by_dt()`, the FIFO-size calculations use shifts/divisions in a compact way that deserve scrutiny when changing word-size tables.

Study notes: The file’s control flow is probe-time capability discovery -> ALSA hw_params configure registers/clock -> trigger start/stop toggles controller/DMA/IRQs. `set_tdm_slot()` enforces 32-bit slots, identical TX/RX masks, up to 16 slots, and stores first/last active slot MMIO offsets for the PIO path. Resume replays per-stream register programming by walking active DAIs.

## `sources/bpf-next/sound/soc/dwc/dwc-pcm.c`
Purpose: Optional PIO-backed PCM component for DesignWare I2S when DMA is unavailable or deliberately not used.

Important symbols/configuration: Macro-generated `dw_pcm_tx_16/32` and `dw_pcm_rx_16/32` move stereo samples between ALSA DMA buffers and the I2S FIFO MMIO registers. `dw_pcm_hardware` constrains the PCM interface to stereo, 32/44.1/48 kHz, S16/S24/S32, fixed period rules, and a continuous managed buffer. `dw_pcm_transfer()` is IRQ-side logic that dereferences RCU-protected current substreams, updates circular pointers atomically, and signals `snd_pcm_period_elapsed()`.

Dependencies/integration: Built only with `CONFIG_SND_DESIGNWARE_PCM`; used by `dwc-i2s.c` when an IRQ is available and the driver chooses PIO. It relies on `struct dw_i2s_dev` fields from `local.h`, especially FIFO threshold, left/right register offsets, transfer callbacks, and RCU substream pointers.

Risks: PIO mode only supports 2-channel operation and uses runtime buffer memory directly from interrupt context, so throughput/latency margins are tighter than DMA mode. The 24-bit format is serviced by the 32-bit transfer helpers, so data layout assumptions come from ALSA/runtime packing. `cmpxchg()` on the pointers avoids torn updates but does not retry on contention; that is probably sufficient because only one IRQ-side producer/consumer is expected.

Study notes: This file is thin but critical for non-DMA systems. Open binds the `dw_i2s_dev` into `runtime->private_data`; `hw_params` only selects transfer function pointers and validates stereo. Start/stop just publish or clear the active substream pointers; actual MMIO traffic occurs from the IRQ handler in `dwc-i2s.c`.

## `sources/bpf-next/sound/soc/dwc/local.h`
Purpose: Shared private header for the DesignWare I2S driver family.

Important symbols/configuration: Defines register offsets, bit fields, component-parameter extraction macros, DMA register constants, channel limits, and `struct dw_i2s_dev`. The private struct combines MMIO/clock/reset handles, capability/quirk flags, DMA and PIO transfer state, TDM state, runtime audio clock config, and RCU-protected substream pointers. It also defines the `union dw_i2s_snd_dma_data` abstraction that lets the same driver support platform-data DMA descriptors and dmaengine DAI DMA data.

Dependencies/integration: Included by both `dwc-i2s.c` and `dwc-pcm.c`. Conditional stubs around `CONFIG_SND_DESIGNWARE_PCM` let the core compile without the PIO helper object.

Risks: The header encodes hardware ABI directly; any mistake in bitfield macros or register offsets affects multiple runtime paths. `dw_i2s_dev` mixes platform-specific and generic state, so new SoC quirks can easily accumulate here.

Study notes: This is the key reference for understanding how probe-time component-parameter registers are decoded and how PIO/DMA/TDM state is shared between the two C files.

## `sources/bpf-next/sound/soc/fsl/Kconfig`
Purpose: Large Kconfig menu for Freescale/NXP/PowerPC/i.MX ASoC support, covering controller drivers, generic utilities, RPMSG transport, and several board/machine drivers.

Important symbols/configuration: Top-level controller options include `SND_SOC_FSL_ASRC`, `SND_SOC_FSL_SAI`, `SND_SOC_FSL_SSI`, `SND_SOC_FSL_SPDIF`, `SND_SOC_FSL_ESAI`, `SND_SOC_FSL_MICFIL`, `SND_SOC_FSL_EASRC`, `SND_SOC_FSL_XCVR`, `SND_SOC_FSL_AUD2HTX`, `SND_SOC_FSL_RPMSG`, and utility/internal options like `SND_SOC_FSL_UTILS`, `SND_SOC_IMX_PCM_DMA`, `SND_SOC_IMX_PCM_FIQ`, `SND_SOC_IMX_AUDIO_RPMSG`, `SND_SOC_IMX_PCM_RPMSG`. Machine/board entries cover PowerPC boards (`SND_SOC_P1022_DS`, `SND_SOC_P1022_RDK`, MPC5200 variants) and i.MX boards/cards (`SND_SOC_EUKREA_TLV320`, `SND_SOC_IMX_ES8328`, `SND_SOC_FSL_ASOC_CARD`, `SND_SOC_IMX_AUDMIX`, `SND_SOC_IMX_HDMI`, `SND_SOC_IMX_RPMSG`, `SND_SOC_IMX_CARD`).

Dependencies/integration: The file encodes many select chains into codec drivers, DMA helpers, and controller IP blocks. Several user-visible options are described as mostly useful for out-of-tree drivers because in-tree users select them automatically. Conditional blocks split PowerPC and i.MX ecosystems cleanly.

Risks: Heavy use of `select` can obscure true dependency graphs and make configuration coupling non-obvious. A few options deliberately allow `COMPILE_TEST`, which broadens build coverage but may hide runtime assumptions.

Study notes: For the visible machine drivers in this work item, the relevant toggles are `SND_MPC52xx_SOC_EFIKA` and `SND_SOC_EUKREA_TLV320`; both pull in their needed CPU-side controller support and codec drivers here.

## `sources/bpf-next/sound/soc/fsl/Makefile`
Purpose: Build rules for Freescale/NXP ASoC controllers, utilities, and board/machine drivers.

Important symbols/configuration: Maps Kconfig symbols to composite objects such as `snd-soc-fsl-sai`, `snd-soc-fsl-ssi`, `snd-soc-fsl-asrc`, `snd-soc-fsl-rpmsg`, `snd-soc-imx-card`, and board-specific modules like `snd-soc-eukrea-tlv320` and `efika-audio-fabric.o`. Some objects are conditionally extended, e.g. `snd-soc-fsl-ssi-$(CONFIG_DEBUG_FS) += fsl_ssi_dbg.o`.

Dependencies/integration: Encodes the directory’s layering: reusable controller/platform objects plus separate machine drivers. The visible `efika-audio-fabric.c` and `eukrea-tlv320.c` each build as standalone objects tied to their respective config options.

Risks: None in isolation; the main value is tracing which source files land in which module names when reading logs or symbol tables.

Study notes: If researching link composition, start here after Kconfig. The naming convention uses `snd-soc-*` prefixes for most machine/controller modules, except legacy standalone objects like `efika-audio-fabric.o`.

## `sources/bpf-next/sound/soc/fsl/efika-audio-fabric.c`
Purpose: Minimal machine/fabric driver for the Efika board using MPC5200 PSC AC97 controllers with the `stac9766` codec.

Important symbols/configuration: Defines two DAI links with `SND_SOC_DAILINK_DEFS`: one analog link (`mpc5200-psc-ac97.0` to `stac9766-hifi-analog`) and one IEC958 link (`mpc5200-psc-ac97.1` to `stac9766-hifi-IEC958`), both using platform `mpc5200-pcm-audio`. `card` is a static `snd_soc_card` named `"Efika"`.

Dependencies/integration: This is old-style board init code using `module_init`, `of_machine_is_compatible("bplan,efika")`, manual `platform_device_alloc("soc-audio", 1)`, `platform_set_drvdata(pdev, &card)`, and `platform_device_add()`. It relies on the legacy `soc-audio` platform model and matching AC97 CPU/platform/codec component names.

Risks: There is no remove path and device lifetime is tied to the manually allocated platform device. The code only probes on a hardcoded machine compatibility and returns `0` after registering the fabricated platform device, so error handling is limited to allocation/add failures. This is legacy ASoC card registration style rather than modern devm/platform-driver patterns.

Study notes: The file contains no dynamic clocking, routing, or controls; its entire job is assembling named components into a two-link sound card on Efika hardware.

## `sources/bpf-next/sound/soc/fsl/eukrea-tlv320.c`
Purpose: i.MX machine driver for Eukrea boards using a TLV320AIC23 codec over SSI/I2S, with both DT-aware and legacy machine-detection paths.

Important symbols/configuration: `eukrea_tlv320_hw_params()` sets codec sysclk to a fixed 12 MHz (`CODEC_CLOCK`), programs a 2-slot TDM layout on the CPU DAI, and tries to set the CPU DAI sysclk input. `eukrea_tlv320_dai` describes one I2S link with codec as bitclock/frame master (`SND_SOC_DAIFMT_CBP_CFP`). Probe parses `eukrea,model`, `ssi-controller`, `codec-handle`, and `fsl,mux-int-port` / `fsl,mux-ext-port` from DT when available; otherwise it falls back to hardcoded legacy component names and machine-type checks.

Dependencies/integration: Depends on the TLV320AIC23 codec header, i.MX SSI identifiers, and the i.MX AUDMUX API. Probe configures AUDMUX differently for older v1 hardware versus v2 hardware, using either machine-type checks or DT-compatible-node discovery. It then registers one `snd_soc_card` with the SSI node as both CPU DAI and platform.

Risks: The file mixes modern DT parsing with legacy `machine_is_*` and `of_find_compatible_node()` fallback logic, which makes bring-up behavior highly board-specific. Some calls ignore return values, notably `snd_soc_dai_set_tdm_slot()`, so misconfiguration there would not abort setup. The codec phandle is looked up indirectly from the SSI node’s `codec-handle`, which is unusual and could be fragile across DT schemas.

Study notes: The most relevant parts are the AUDMUX setup branches and the dual DT/non-DT initialization model. This is a board glue layer, not a codec/controller implementation; all real audio transport work lives in the SSI and TLV320 drivers it binds together.
