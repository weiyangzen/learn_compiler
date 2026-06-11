## `sources/bpf-next/sound/soc/sunxi/sun50i-dmic.c`
- Purpose: ASoC CPU DAI/platform driver for the Allwinner H6 digital microphone controller; capture-only, with DMAengine-backed RX and simple per-channel volume controls.
- Key symbols/config: `sun50i_dmic_dev` holds clocks/reset/regmap/DMA state; `sun50i_dmic_hw_params()` programs channel count, HPF mask, sample width, FIFO mode, MCLK family (`22.5792 MHz` vs `24.576 MHz`), sample-rate code from `dmic_rate_s`, DMA bus width, and oversample bit; probe wires MMIO regmap, `"bus"`/`"mod"` clocks, optional reset, runtime PM, and DMA PCM registration.
- Integration/risks/study notes: Depends on regmap, clk/reset, runtime PM, DMAengine PCM, and DT match `allwinner,sun50i-h6-dmic`; trigger path only toggles DRQ/global enable, so most format/rate state must already be correct; `sig_bits = 21` is notable for userspace format expectations, and remove never reasserts reset.

## `sources/bpf-next/sound/soc/sunxi/sun8i-adda-pr-regmap.c`
- Purpose: Tiny regmap backend for the analog PRCM audio window used by multiple Allwinner codecs; it abstracts the indirect 5-bit-address/8-bit-data access mechanism.
- Key symbols/config: `adda_reg_read()` and `adda_reg_write()` drive `ADDA_PR_RESET`, `ADDA_PR_WRITE`, address, and data fields via MMIO; `adda_pr_regmap_cfg` exposes `reg_bits = 5`, `val_bits = 8`, `fast_io = true`, `max_register = 31`.
- Integration/risks/study notes: Exported `sun8i_adda_pr_regmap_init()` is the only public entry point and is consumed by the analog codec driver; no explicit polling/acknowledge exists around writes, so correctness relies on the access protocol being synchronous.

## `sources/bpf-next/sound/soc/sunxi/sun8i-adda-pr-regmap.h`
- Purpose: Public declaration for the analog PR regmap initializer shared across Sun8i codec code.
- Key symbols/config: Exposes `sun8i_adda_pr_regmap_init(struct device *dev, void __iomem *base)`.
- Integration/risks/study notes: Very small ABI surface; any change to the regmap access semantics must stay compatible with callers that treat the returned `regmap` like a normal byte-wide register bank.

## `sources/bpf-next/sound/soc/sunxi/sun8i-codec-analog.c`
- Purpose: Analog-side ASoC component for Allwinner internal codecs; it contributes mixer controls, DAPM widgets/routes, and SoC-specific feature subsets, but no DAI of its own.
- Key symbols/config: Large register/bitfield block for analog controls; feature-building helpers such as `sun8i_codec_add_headphone()`, `sun8i_codec_add_linein()`, `sun8i_codec_add_lineout()`, `sun8i_codec_add_mic2()` are gated by `sun8i_codec_analog_quirks`; probe builds a PR regmap using `sun8i_adda_pr_regmap_init()` and registers `sun8i_codec_analog_cmpnt_drv`.
- Integration/risks/study notes: Depends on the separate digital codec DAPM context and explicitly comments that some links must be done at card level; `sun8i_headphone_amp_event()` sleeps `700 ms` in a DAPM event, which is important for latency/power sequencing; mixer special-casing is incomplete by the file’s own `TODO`, so non-V3s odd combinations may need review.

## `sources/bpf-next/sound/soc/sunxi/sun8i-codec.c`
- Purpose: Digital-side ASoC codec driver for Allwinner A33/A64-class internal codecs; it manages three AIF DAIs, clocking, digital mixers/muxes, DAPM graph, runtime PM, and optional headset jack detection.
- Key symbols/config: `sun8i_codec` tracks regmap/clocks/quirks/AIF state/jack state; `sun8i_codec_set_fmt()`, `set_tdm_slot()`, `hw_params()`, and `hw_free()` coordinate per-AIF format, slot geometry, shared SYSCLK rate, and exclusive clock ownership; the DAPM graph exposes AIF1/2/3 mixers, stereo muxes, DAC/ADC supplies, and optional legacy widgets for old DTs.
- Integration/risks/study notes: Strongly coupled to the analog component through shared DAPM names (`ADCL`, `DACR`, etc.); AIF2 and AIF3 must share rate/bit-clock geometry and the code enforces that with `-EBUSY`; jack detection is a real state machine using delayed work/HBIAS timing and is the highest-risk area; `sun8i_codec_aif_event()` derives AIF index from `w->sname[3]`, which is concise but brittle if stream names ever change.

## `sources/bpf-next/sound/soc/tegra/Kconfig`
- Purpose: Build-time feature map for Tegra ASoC support, covering core transport blocks, AHUB-era processing blocks, and machine drivers.
- Key symbols/config: `SND_SOC_TEGRA` is the umbrella option and selects `REGMAP_MMIO` plus generic DMAengine PCM; per-block options such as `SND_SOC_TEGRA210_DMIC`, `..._ASRC`, `..._DSPK`, `..._AMX/ADX/MIXER/OPE` enable component drivers; machine-driver configs mostly `select SND_SOC_TEGRA_MACHINE_DRV` plus the external codec driver.
- Integration/risks/study notes: The dependency graph matters: older Tegra20/30 blocks pull in DAS/AHUB helpers, and machine drivers are intentionally separate from controller blocks; if a driver is present in `Makefile` but missing here, it is effectively dead code.

## `sources/bpf-next/sound/soc/tegra/Makefile`
- Purpose: Object assembly map for Tegra ASoC components and machine drivers.
- Key symbols/config: `snd-soc-tegra*-y` aggregates per-module object lists, including multi-object modules like `tegra210-ope` and `tegra210-admaif`; `obj-$(CONFIG_...)` lines mirror Kconfig switches and decide which modules build.
- Integration/risks/study notes: This file is the concrete linkage layer for the Kconfig graph; mismatches between config names here and in Kconfig or source filenames will surface as silent non-builds rather than runtime issues.

## `sources/bpf-next/sound/soc/tegra/tegra186_asrc.c`
- Purpose: ASoC component/DAI driver for Tegra186/Tegra264 asynchronous sample-rate conversion, exposing six active ASRC lanes plus a seventh RX path used for ratio-update/depacketizer routing.
- Key symbols/config: `tegra186_asrc` stores per-lane ratio source/int/frac/hwcomp/threshold state; `*_hw_params()` programs RX/TX thresholds and CIF packing via `tegra_set_cif()`, and TX additionally configures HW ratio compensation and SW ratio locking; controls expose ratio source, integer/fractional parts, HW compensation disable, and thresholds; runtime resume restores scratch ARAM address, global enable, cached regs, and SW ratios.
- Integration/risks/study notes: Depends on `tegra186_asrc.h`, `tegra_cif.h`, regmap cache, runtime PM, and DT `nvidia,tegra186-asrc` / `nvidia,tegra264-asrc`; lane IDs are split between RX DAIs `0..6` and TX DAIs `7..12`, so the `id - 7` convention is central; visible control tables appear to map “Stream6 Input Threshold” to stream `4` instead of `5`, and `regcache_sync()` resume errors are ignored.

## `sources/bpf-next/sound/soc/tegra/tegra186_asrc.h`
- Purpose: Register map, bitfields, per-lane state structs, and SoC data definitions for the Tegra186/Tegra264 ASRC block.
- Key symbols/config: Defines per-stream offsets/stride (`0x80`), global registers, ratio-source values, ARAM base addresses, default threshold/compensation constants, and structs `tegra186_asrc_lane`, `tegra_asrc_soc_data`, `tegra186_asrc`.
- Integration/risks/study notes: This header is the hardware contract for the `.c` file; the distinction between `STREAM_MAX = 6` and the extra RX7 datapath in the driver is worth remembering when tracing DAI/widget numbering.

## `sources/bpf-next/sound/soc/tegra/tegra186_dspk.c`
- Purpose: ASoC driver for the Tegra186 digital speaker controller, converting PCM from AHUB/CIF into oversampled 1-bit PDM-like output for speaker codecs.
- Key symbols/config: `tegra186_dspk` caches user-selected FIFO threshold, OSR, LR polarity, channel mode, and mono/stereo conversions; `tegra186_dspk_hw_params()` sets CIF shape, clamps FIFO threshold, derives the DSPK clock as `OSR * sample_rate * 4`, updates `CORE_CTRL`, and relies on runtime PM to gate the hardware clock.
- Integration/risks/study notes: Depends on `tegra186_dspk.h`, `tegra_cif.h`, regmap cache, and a `"dspk"` clock; DAI topology is asymmetric, with a front `DSPK-CIF` path and a `DSPK-DAP` playback path that actually runs `hw_params`; user controls only mutate software state until stream setup, and resume ignores `regcache_sync()` failure.

## `sources/bpf-next/sound/soc/tegra/tegra186_dspk.h`
- Purpose: Register and bitfield definitions plus cached-state struct for the Tegra186 DSPK driver.
- Key symbols/config: Defines `CORE_CTRL` field shifts/masks, FIFO depth, OSR factor/clock ratio, enums for OSR, channel selection, and LR select, and `struct tegra186_dspk`.
- Integration/risks/study notes: Mostly a pure hardware description header; changes here directly affect clock/math and control encoding in `tegra186_dspk.c`.

## `sources/bpf-next/sound/soc/tegra/tegra20_ac97.c`
- Purpose: Tegra20 AC’97 controller/PCM driver with custom AC’97 bus ops, DMA setup, GPIO-based cold/warm reset handling, and basic playback/capture trigger control.
- Key symbols/config: Global `workdata` backs the `snd_ac97_bus_ops` callbacks because the legacy AC’97 API only allows one live codec; read/write/reset helpers poll controller status/CMD bits; probe acquires reset control, clock, MMIO regmap, codec reset/sync GPIOs, DMA addresses, registers the component/DAI, and hooks Tegra PCM.
- Integration/risks/study notes: Depends on `tegra20_ac97.h`, GPIO descriptors, reset, clock, regmap, ASoC AC’97 ops, and Tegra PCM helper APIs; the singleton `workdata` is the main architectural limitation and makes multi-instance support effectively impossible in this design.

## `sources/bpf-next/sound/soc/tegra/tegra20_ac97.h`
- Purpose: Hardware definitions and driver-private struct for the Tegra20 AC’97 controller.
- Key symbols/config: Enumerates controller/CMD/status/FIFO offsets, bit masks for reset/busy/status/interrupt behavior, and `struct tegra20_ac97` with clock, reset, regmap, GPIOs, and DMA descriptors.
- Integration/risks/study notes: Serves both register encoding and runtime state layout; any extension to multi-codec or richer FIFO handling would likely start by changing this struct.

## `sources/bpf-next/sound/soc/tegra/tegra20_das.c`
- Purpose: Very small driver for Tegra20 DAS, the digital audio switch/crossbar used to connect DAP pins and DAC/I2S/AC97 engines.
- Key symbols/config: Register-field macros describe DAP-to-DAC and DAC-to-DAP muxing; helpers `tegra20_das_connect_dap_to_dac()` and `...connect_dac_to_dap()` simply write the mux registers; probe creates a regmap and installs a minimal default routing for DAP1/DAC1 and DAP3/DAC3.
- Integration/risks/study notes: No DAI/component/DAPM exposure is visible here; the file explicitly states the driver is “dumb” and performs no validation, so bad routes are possible if later code writes conflicting values.

## `sources/bpf-next/sound/soc/tegra/tegra20_i2s.c`
- Purpose: Tegra20 I2S controller driver with runtime PM, DMAengine hookup, DAI format programming, clock derivation, and optional rate filtering for fixed-parent-clock deployments.
- Key symbols/config: `tegra20_i2s_set_fmt()` maps ASoC clock/provider and protocol flags into controller bits; `hw_params()` chooses sample width, packed FIFO mode, sets `clk_i2s = rate * channels * bits * 2`, programs timing/attention levels, and `trigger()` toggles FIFO1/FIFO2 enable; startup may add a dynamic rate constraint using the parent clock.
- Integration/risks/study notes: Depends on `tegra20_i2s.h`, runtime PM, reset, regmap, DMAengine PCM, and DT property `nvidia,fixed-parent-rate`; the DAI template advertises only `S16_LE` even though `hw_params()` has explicit `S24_LE`/`S32_LE` handling, which is a visible capability mismatch worth checking.

## `sources/bpf-next/sound/soc/tegra/tegra20_i2s.h`
- Purpose: Register map, bit encodings, and private state struct for the Tegra20 I2S block.
- Key symbols/config: Defines control/status/timing/FIFO offsets, bit-format and bit-size encodings, FIFO attention-level constants, and `struct tegra20_i2s` containing the mutable DAI instance, clock, DMA data, regmap, and reset control.
- Integration/risks/study notes: The header exposes broader hardware capability than the current DAI caps use; useful when checking whether the narrow userspace format advertisement is intentional or stale.

## `sources/bpf-next/sound/soc/tegra/tegra20_spdif.c`
- Purpose: Playback-oriented Tegra20 SPDIF controller driver with runtime PM, DMA hookup, audio-clock selection, and fixed-parent-rate filtering for coexistence with shared audio PLL users.
- Key symbols/config: `hw_params()` only accepts `S16_LE`, sets packed 16-bit mode, picks FIFO trigger level, maps common sample rates to exact SPDIF clock targets up to `192 kHz`, and warns if the resulting clock differs; `trigger()` only enables/disables TX; probe uses devm runtime PM and Tegra PCM registration.
- Integration/risks/study notes: Depends on `tegra20_spdif.h`, reset, `"out"` clock, regmap, and Tegra PCM helpers; the DAI advertises only `32/44.1/48 kHz` playback while `hw_params()` contains cases through `192 kHz`, so either capabilities are intentionally constrained or the exposed caps lag the implementation.

## `sources/bpf-next/sound/soc/tegra/tegra20_spdif.h`
- Purpose: Detailed register/bitfield description and private state struct for Tegra20 SPDIF TX/RX hardware.
- Key symbols/config: Covers control/status/strobe/FIFO/channel-status/user-data registers and all packing/bit-mode attention-level macros; `struct tegra20_spdif` stores the output clock, DMA descriptors, regmap, and reset control.
- Integration/risks/study notes: This header is unusually exhaustive and useful for hardware bring-up; some mask macros reference unprefixed shift names (`SPDIF_DATA_FIFO_CSR_*_SHIFT`), which would be a compile-time hazard if those particular macros are used later.
