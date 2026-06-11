## `sources/bpf-next/sound/soc/tegra/tegra30_i2s.c`
- Purpose: ASoC CPU-DAI/platform driver for Tegra30/Tegra124 I2S, handling register programming, runtime PM, AHUB FIFO routing, DMA hookup, and DAI registration.
- Important symbols: `tegra30_i2s_set_fmt()` maps ASoC DAIFMT to `TEGRA30_I2S_CTRL`; `tegra30_i2s_hw_params()` only accepts 2-channel `S16_LE`, computes `i2sclock = rate * channels * sample_size * 2`, programs `TIMING`, CIF, and `OFFSET`; `tegra30_i2s_trigger()` toggles AHUB FIFOs plus TX/RX transfer-enable bits; `tegra30_i2s_set_tdm()` programs slot masks/count and forces minimum FSYNC width.
- Dependencies: Linux clock/regmap/PM/device-tree APIs; Tegra AHUB helpers such as `tegra30_ahub_allocate_*fifo()`, `tegra30_ahub_set_rx_cif_source()`, `tegra30_ahub_enable_*fifo()`, and SoC-specific CIF programming callbacks from `tegra30_i2s_soc_data`.
- Integration role: Binds on `"nvidia,tegra30-i2s"` / `"nvidia,tegra124-i2s"`, allocates AHUB FIFOs using DT `nvidia,ahub-cif-ids`, registers a single DAI plus DMAengine PCM platform, and exposes playback/capture DMA channels to the common Tegra PCM layer.
- Risks: format support is intentionally narrow (`S16_LE`, stereo, 8-96 kHz); `pm_runtime_get_sync()` return values are ignored in `set_fmt()`/`set_tdm()`; capture/playback routing uses `set_rx_cif_source()` in both directions, so AHUB API semantics matter; error path overwrites DAI registration failure with `-ENOMEM`.
- Study notes: runtime suspend caches registers and gates `clk_i2s`; resume re-enables the clock then `regcache_sync()`s. Playback start enables AHUB FIFO before `XFER_EN_TX`; capture stop disables `XFER_EN_RX` before turning off the FIFO.

## `sources/bpf-next/sound/soc/tegra/tegra30_i2s.h`
- Purpose: Register map, bitfield definitions, and driver-private structs for Tegra30 I2S.
- Important symbols: register offsets `TEGRA30_I2S_CTRL` through `TEGRA30_I2S_LCOEF_2_4_2`; control-field macros for transfer enable, master/slave mode, frame format, LRCK polarity, bit size, timing, offsets, TDM slot masks, flow counters, and filter coefficients.
- Key structs: `tegra30_i2s_soc_data` abstracts SoC-specific CIF programming; `tegra30_i2s` stores clock, AHUB CIF IDs, DMA channel names/data, regmap, and PCM config.
- Dependencies: `tegra_pcm.h`, AHUB enums/types referenced from `tegra30_ahub.h`, DMAengine DAI DMA data.
- Integration role: Shared contract between `tegra30_i2s.c` and Tegra AHUB/PCM helpers; especially important for ABI-like register programming.
- Risks: field names encode hardware semantics directly, so misuse is easy; `cif_id` exists in `struct tegra30_i2s` but is not used in the visible driver.
- Study notes: `*_MASK_US` macros expose raw unshifted hardware widths; slot controls are only 8 bits wide for RX/TX masks.

## `sources/bpf-next/sound/soc/tegra/tegra_asoc_machine.c`
- Purpose: Generic Tegra machine-driver framework plus a large table of board/codec-specific single-link sound cards.
- Important symbols: `tegra_asoc_machine_init()` creates GPIO-backed headphone/headset/mic jacks; `tegra_machine_hw_params()` selects PLLA/base clocks by sample-rate family and programs codec MCLK via `snd_soc_dai_set_sysclk()`; `tegra_asoc_machine_probe()` parses DT phandles, optional GPIOs, routing, clocks, and card capabilities from `tegra_asoc_data`.
- Dependencies: ASoC card/DAPM/jack APIs, GPIO consumer API, common Tegra machine metadata from `tegra_asoc_machine.h`, DT properties like `nvidia,audio-codec`, `nvidia,i2s-controller`, `nvidia,ac97-controller`, `nvidia,audio-routing`, `nvidia,model`.
- Integration role: Central reusable machine layer for many Tegra boards/codecs. Codec-specific blocks at the bottom provide `snd_soc_dai_link`, `snd_soc_card`, `tegra_asoc_data`, and `of_match` entries while sharing the same probe path.
- Risks: card objects and DAI links are file-static and reused per compatible, so this code assumes one instance per template; `hp_jack_gpio_active_low` exists but generic init does not use it; legacy DT clock-parent fixup mutates clock topology at runtime.
- Study notes: sample-rate handling splits into 44.1k-family vs 48k-family with SoC-dependent PLLA base clocks. Some cards add common controls/widgets/ops; others override `.init` for codec-specific behavior like forcing mic bias.

## `sources/bpf-next/sound/soc/tegra/tegra_asoc_machine.h`
- Purpose: Shared machine-driver metadata and probe/init declarations for Tegra board drivers.
- Important symbols: `struct tegra_asoc_data` describes per-board policy: MCLK calculator, optional codec device name, jack naming/polarity, common control/widget enabling, jack creation flags, and AC97 mode; `struct tegra_machine` stores runtime clocks, GPIOs, and jack pointers.
- Dependencies: forward declarations only; intended to be lightweight and included by multiple machine drivers.
- Integration role: Interface between generic machine code and codec/board-specific wrappers like `tegra_wm8903.c` and `tegra_wm8962.c`.
- Risks: `gpiod_ear_sel` is present but unused in visible code; `hp_jack_gpio_active_low` only has effect if a caller explicitly handles it.
- Study notes: `mclk_id` defaults matter because `tegra_machine_hw_params()` forwards it to codec `set_sysclk`.

## `sources/bpf-next/sound/soc/tegra/tegra_audio_graph_card.c`
- Purpose: Tegra machine driver built on the generic audio-graph/simple-card utilities instead of hardcoded codec tables.
- Important symbols: `need_clk_update()` limits PLL retuning to CPU DAIs whose driver name contains `"I2S"`, `"DMIC"`, or `"DSPK"`; `tegra_audio_graph_update_pll()` picks `PLLA`/`PLLA_OUT0` rates per sample-rate family and halves `plla_out0` if BCLK would require a divider above `128`; `tegra_audio_graph_hw_params()` updates clocks then defers to `simple_util_hw_params()`.
- Dependencies: `sound/graph_card.h` simple-util/audio-graph framework, clock API, OF match data providing `struct tegra_audio_cdata`.
- Integration role: Registers `tegra-audio-graph-card` for newer graph-described Tegra boards; probe allocates `tegra_audio_priv`, installs card ops/probe callback, and lets `audio_graph_parse_of()` build the topology.
- Risks: `need_clk_update()` relies on substring matches in driver names, which is brittle; only listed sample rates are accepted; divider workaround is documented as primarily for I2S minimum-clock cases.
- Study notes: SoC data varies by chip generation (`tegra210`, `186`, `238`, `264`) mainly in PLLA source rates, while `PLLA_OUT0` targets stay at 49.152/45.1584 MHz.

## `sources/bpf-next/sound/soc/tegra/tegra_cif.h`
- Purpose: Inline helpers and bitfield definitions for Tegra Audio CIF register programming.
- Important symbols: `struct tegra_cif_conf`; `tegra_set_cif()` for standard field layout; `tegra264_set_cif()` for Tegra264’s shifted `audio_ch`, `client_ch`, and `audio_bits` fields; `TEGRA_ACIF_UPDATE_MASK` masks writable bits.
- Dependencies: `regmap`.
- Integration role: Low-level reusable ABI helper for audio front-end/back-end blocks that expose CIF control registers.
- Risks: helpers assume `audio_ch`/`client_ch` are 1-based and subtract one; incorrect caller values silently encode wrong register fields.
- Study notes: bit-width encodings use hardware values `1/3/5/7` for 8/16/24/32 bits rather than raw widths.

## `sources/bpf-next/sound/soc/tegra/tegra_isomgr_bw.c`
- Purpose: Tracks ADMA PCM stream bandwidth and pushes aggregate requirements into Linux interconnect QoS.
- Important symbols: `tegra_isomgr_adma_setbw()` computes KB/s as `channels * (rate / 1000) * sample_bytes`, keeps per-stream/per-device accounting, clamps to `max_bw`, and calls `icc_set_bw()`; `tegra_isomgr_adma_register()` acquires ICC path `"write"`, sizes bookkeeping arrays from ADMAIF SoC data, and initializes mutex/state.
- Dependencies: interconnect framework, PCM runtime metadata, `tegra210_admaif.h` private structs.
- Integration role: Optional bandwidth governor attached to Tegra ADMAIF DAIs; no-op if interconnect path is missing or isomgr was not registered.
- Risks: bandwidth arithmetic truncates `rate / 1000`; stop path subtracts stored bandwidth without extra underflow checks; device-number bounds rely on `soc_data->num_ch`.
- Study notes: `max_bw` is computed pessimistically from `STREAM_TYPE * MAX_SAMPLE_RATE * MAX_BYTES_PER_SAMPLE * max_stream_ch * max_pcm_device`.

## `sources/bpf-next/sound/soc/tegra/tegra_isomgr_bw.h`
- Purpose: Public definitions for Tegra ADMA interconnect bandwidth management.
- Important symbols: `STREAM_TYPE` fixed at 2 for playback/capture; `struct tegra_adma_isomgr` contains mutex, ICC path, per-device bandwidth arrays, current total, and maxima.
- Dependencies: mutex, ICC path, ASoC/PCM types in implementation.
- Integration role: Shared header consumed by ADMAIF code and `tegra_isomgr_bw.c`.
- Risks: structure exposes raw pointers/integers with no encapsulation; callers must respect stream index convention.
- Study notes: APIs are lifecycle-based: register, set/reset bandwidth on stream state changes, unregister.

## `sources/bpf-next/sound/soc/tegra/tegra_pcm.c`
- Purpose: Tegra DMAengine PCM support layer reused by Tegra ASoC CPU DAIs.
- Important symbols: `tegra_pcm_hardware` constrains period/buffer sizes; `tegra_pcm_platform_register*()` wrap DMAengine PCM registration; `tegra_pcm_open()` requests DMA channel by DAI-provided `chan_name`, applies period-byte step constraint of 8, and sets `wait_time = 500`; `tegra_pcm_hw_params()` translates ALSA params into `dma_slave_config`; `tegra_pcm_new()` allocates a fixed WC DMA buffer and works around old DTs with `iommus` on the top-level sound node.
- Dependencies: DMAengine PCM helpers, DMA mapping, ASoC runtime/DAI APIs.
- Integration role: Common PCM backend for Tegra CPU drivers such as `tegra30_i2s.c`, which pass channel names and DMA addresses into this layer.
- Risks: `tegra_pcm_open()` returns `-ENODEV` on DMA request failure without preserving detailed error; playback/capture hardcode 4-byte bus width and `maxburst = 8` in hw_params.
- Study notes: registration-with-channel-names sets `config->dma_dev = dev->parent`, not the card/DAI device itself.

## `sources/bpf-next/sound/soc/tegra/tegra_pcm.h`
- Purpose: Function declarations for the Tegra PCM helper layer.
- Important symbols: open/close/hw_params/pointer/new hooks plus platform registration helpers.
- Dependencies: DMAengine PCM and ALSA core headers.
- Integration role: Shared include for Tegra CPU DAI drivers and components wiring common PCM callbacks.
- Risks: header is thin; behavior lives entirely in `tegra_pcm.c`.
- Study notes: exported API separates PCM component-style callbacks from platform registration functions.

## `sources/bpf-next/sound/soc/tegra/tegra_wm8903.c`
- Purpose: Tegra machine driver specialization for WM8903-based boards, layered on the generic Tegra machine framework.
- Important symbols: `tegra_wm8903_mclk_rate()` picks `128x` or `256x` sample-rate scaling and enforces at least 6 MHz; `tegra_wm8903_init()` optionally fixes legacy HP-detect polarity handling, runs common machine init, and if no GPIO mic detect exists, creates a mic jack and enables codec-side `wm8903_mic_detect()`; `tegra_wm8903_remove()` disables codec mic detection.
- Dependencies: WM8903 codec API from `../codecs/wm8903.h`, Tegra generic machine probe/init, GPIO polarity query via `gpiod_is_active_low()`.
- Integration role: Supplies card/link/of-match data for multiple legacy and current WM8903 board compatibles, all using `tegra_asoc_machine_probe()`.
- Risks: headphone-detect polarity compatibility logic is intentionally odd and depends on historical DT mistakes; card and link structures are static singletons.
- Study notes: legacy compatibles use `tegra_wm8903_data_legacy` with `hp_jack_gpio_active_low = true`; modern compatible uses the normal data block.

## `sources/bpf-next/sound/soc/tegra/tegra_wm8962.c`
- Purpose: Tegra machine driver specialization for WM8962-based boards.
- Important symbols: `tegra_wm8962_mclk_rate()` chooses fixed 12.288/11.2896/12 MHz MCLK buckets by sample-rate family; `tegra_wm8962_init()` runs generic Tegra jack/GPIO setup, optionally creates a codec-driven mic jack via `wm8962_mic_detect()`, and forces `MICBIAS`; `tegra_wm8962_remove()` disables mic detection.
- Dependencies: WM8962 codec API, Tegra generic machine layer.
- Integration role: Thin board wrapper around `tegra_asoc_machine_probe()` for `"nvidia,tegra-audio-wm8962"`.
- Risks: same static-card singleton pattern as other Tegra machine files; unsupported sample rates fall back to 12 MHz rather than erroring.
- Study notes: unlike WM8903, there is no legacy GPIO-polarity compatibility path.

## `sources/bpf-next/sound/soc/ti/Kconfig`
- Purpose: Build-time configuration menu for TI ASoC platform, CPU DAI, and machine drivers.
- Important symbols/configuration: helper DMAengine PCM symbols `SND_SOC_TI_EDMA_PCM`, `SND_SOC_TI_SDMA_PCM`, `SND_SOC_TI_UDMA_PCM`; CPU DAIs like `SND_SOC_DAVINCI_ASP`, `SND_SOC_DAVINCI_MCASP`, `SND_SOC_OMAP_*`; machine drivers like `SND_SOC_DAVINCI_EVM`, `SND_SOC_OMAP_AMS_DELTA`, `SND_SOC_J721E_EVM`.
- Dependencies: arch/platform gates (`ARCH_DAVINCI`, `ARCH_OMAP*`, `COMMON_CLK`, `I2C`, codec Kconfig symbols, etc.) plus `COMPILE_TEST` escape hatches.
- Integration role: Controls which TI objects from `Makefile` are built and selects required generic DMAengine PCM backends.
- Risks: dependency expressions vary in precedence, e.g. several `depends on ... || COMPILE_TEST && COMMON_CLK` lines rely on Kconfig operator rules.
- Study notes: `SND_SOC_DAVINCI_MCASP` selects all three TI DMA backends because runtime probing chooses EDMA/SDMA/UDMA.

## `sources/bpf-next/sound/soc/ti/Makefile`
- Purpose: Maps TI ASoC Kconfig symbols to object files.
- Important symbols/configuration: backend objects `snd-soc-ti-{edma,sdma,udma}`; CPU DAI objects `snd-soc-davinci-asp`, `snd-soc-davinci-mcasp`, `snd-soc-omap-*`; machine drivers like `snd-soc-davinci-evm`, `snd-soc-ams-delta`.
- Dependencies: directly paired with `Kconfig` symbols.
- Integration role: Defines final kernel module/object composition for the TI ASoC subtree.
- Risks: none in logic beyond normal Kbuild mapping; note that `davinci-mcasp.o` is one monolithic CPU DAI object despite multiple DMA backends.
- Study notes: useful as an index of source ownership and symbol-to-file mapping.

## `sources/bpf-next/sound/soc/ti/ams-delta.c`
- Purpose: Full machine driver for the Amstrad E3/Delta phone, combining ASoC DAPM, GPIO mute control, a custom “Audio Mode” mixer control, and a TTY line discipline to steer a modem-controlled CX20442 codec.
- Important symbols: DAPM widgets/routes for handset vs speakerphone paths; `ams_delta_set_audio_mode()` / `ams_delta_get_audio_mode()` translate enum selections into pin states and AGC; hook-switch jack and GPIO setup; `cx81801_*` line-discipline callbacks use `v253_ops`, a timer, and `modem_codec` GPIO pulses to apply modem-side codec commands; `ams_delta_mute()` multiplexes digital mute over the same hardware path.
- Dependencies: GPIO, TTY line discipline API, ASoC jack/DAPM, OMAP McBSP, CX20442 codec header.
- Integration role: Single-card board driver with tightly board-specific behavior, including registering `N_V253` line discipline at runtime and mutating codec DAI ops if needed.
- Risks: heavy use of global statics makes this effectively single-instance; shares mute/config-pulse hardware and uses spinlocks/timers to avoid races; line-discipline behavior depends on modem responses ending with `'\r'`; mutates `codec_dai->driver->ops` at runtime if absent.
- Study notes: even without the line discipline, the card still registers and basic audio can work. Hook-switch DAPM linkage is only added after first modem response completes setup.

## `sources/bpf-next/sound/soc/ti/davinci-evm.c`
- Purpose: Machine driver for TI DaVinci EVM boards using TLV320AIC3X over McASP.
- Important symbols: `evm_startup()` / `evm_shutdown()` gate optional `mclk`; `evm_hw_params()` programs both codec and CPU sysclk to `drvdata->sysclk`; `evm_aic3x_init()` adds widgets/routes and optionally parses DT routing; `davinci_evm_probe()` fills a placeholder DAI link from DT phandles and clock properties.
- Dependencies: ASoC card/link APIs, DT properties `ti,audio-codec`, `ti,mcasp-controller`, `ti,model`, `ti,codec-clock-rate`, optional `mclk`.
- Integration role: Binds `"ti,da830-evm-audio"` and turns a generic static card template into a DT-specific single-link card.
- Risks: `evm_soc_card` and matched `snd_soc_dai_link` are static globals mutated during probe; only one compatible is listed here; error paths manually `of_node_put()` and clear DAI link nodes.
- Study notes: if `ti,codec-clock-rate` is absent, probe requires a real `mclk`; if both exist, it attempts `clk_set_rate()` and warns if the achieved rate differs.

## `sources/bpf-next/sound/soc/ti/davinci-i2s.c`
- Purpose: CPU DAI driver for the DaVinci ASP block, exposed as an I2S/DSP/TDM interface even though the hardware naming overlaps with “McBSP”.
- Important symbols: `davinci_i2s_set_dai_fmt()` programs SPCR/PCR/SRGR for clocking, polarity, and supported formats (`I2S` via DSP_A-style workaround, `DSP_A`, `DSP_B`); `davinci_i2s_set_tdm_slot()` requires TX/RX masks to enable all slots; `davinci_i2s_hw_params()` computes frame/clock setup, supports channel-combine optimization, and configures XCR/RCR; trigger/prepare/start/stop control XRST/RRST/FRST/GRST sequencing.
- Dependencies: memory-mapped register access, clocks, EDMA PCM backend, ASoC DAI/DMAengine APIs, DT properties `ti,T1-framing-tx` / `ti,T1-framing-rx`.
- Integration role: Registers one CPU DAI named `davinci-i2s`/`davinci-mcbsp`-style component and an EDMA PCM platform; machine drivers like `davinci-evm.c` connect to it.
- Risks: true I2S is not fully supported and relies on contiguous data/codec behavior; many format/clock combinations reject TDM; some diagnostics still use `printk()`/`pr_debug()` rather than structured device logging.
- Study notes: probe supports legacy DMA resource numbers or OF `tx`/`rx` channel names; `ext_clk` can be used as sample-rate-generator source. Playback prepare deliberately toggles reset to clear possible `XSYNCERR`.

## `sources/bpf-next/sound/soc/ti/davinci-i2s.h`
- Purpose: Minimal header for DaVinci ASP/McBSP divider IDs.
- Important symbols: `enum davinci_mcbsp_div` with `DAVINCI_MCBSP_CLKGDV`.
- Dependencies: none beyond consumers in machine or CPU DAI code.
- Integration role: public constant for `set_clkdiv()` callers.
- Risks: intentionally tiny; all hardware semantics live in the `.c` file.
- Study notes: only sample-rate-generator divider is exposed.

## `sources/bpf-next/sound/soc/ti/davinci-mcasp.c`
- Purpose: Large, feature-rich CPU DAI driver for TI McASP supporting IIS/TDM and DIT/SPDIF modes, multiple serializers, multiple DMA engines, runtime PM save/restore, and optional GPIO-chip exposure for unused pins.
- Important symbols: `struct davinci_mcasp` tracks format, TDM slot config, serializer directions, DMA data, clocks, IRQ masks, FIFO settings, and runtime constraints. Core flows are `davinci_mcasp_set_dai_fmt()`, `davinci_mcasp_set_sysclk()`, `davinci_mcasp_set_clkdiv()`, `davinci_mcasp_set_tdm_slot()`, `davinci_mcasp_hw_params()`, and start/stop helpers that manipulate `GBLCTL*`, FIFOs, IRQ enable, and pin directions.
- Dependencies: ASoC DAI/DMAengine APIs, runtime PM, DT parsing, EDMA/SDMA/UDMA registration helpers, GPIO chip support, McASP platform data / register definitions from `davinci-mcasp.h`.
- Integration role: Central TI CPU DAI for modern DaVinci/AM33xx/DRA7/OMAP McASP. Probe parses DT/platform data, configures serializers and DMA addresses, picks DMA backend dynamically by inspecting the DMA controller compatible, registers one DAI instance selected by `op_mode`, and can fall back to GPIO-only behavior if audio DT properties are missing.
- Risks: very stateful and format-sensitive; many static constraints depend on serializer counts, TDM masks, async/sync mode, and whether another stream is already active. Static DAI array exposes `.0` for IIS and `.1` for DIT, but probe only registers one entry chosen by `op_mode`. Runtime PM save/restore assumes listed register context is sufficient.
- Study notes: notable advanced behavior includes implicit BCLK-divider calculation with PPM error reporting, per-stream hardware rules for rate/format/channel constraints, AFIFO burst tuning based on serializers, and optional GPIO-controller mode on unused McASP pins. In sync mode, capture can depend on TX clocks/frame generation.

## `sources/bpf-next/sound/soc/ti/davinci-mcasp.h`
- Purpose: Register definitions, bitfields, pin indices, op-mode clock IDs, and divider IDs for McASP.
- Important symbols: register offsets for control, format, TDM, serializer, DIT, buffer, and AFIFO blocks; bit macros like `TX_ASYNC`, `AFSXE`, `AHCLKXE`, `XUNDRN`, `ROVRN`; clock source IDs `MCASP_CLK_HCLK_*`; divider IDs `MCASP_CLKDIV_*`.
- Dependencies: consumed extensively by `davinci-mcasp.c`.
- Integration role: Hardware ABI contract for McASP register programming and machine-driver clock configuration.
- Risks: several field macros accept raw values with minimal guarding; callers must know whether values are pre-shifted or literal.
- Study notes: op-mode-specific constants show how the driver separates AUXCLK/HCLK and BCLK/FS-ratio programming, including TX-only/RX-only variants for async mode.

## `sources/bpf-next/sound/soc/ti/edma-pcm.c`
- Purpose: Generic TI eDMA-backed DMAengine PCM platform driver wrapper.
- Important symbols: `edma_pcm_hardware` supports pause/resume, no-period-wakeup, up to 128 KiB buffers and up to 19 periods; `edma_pcm_platform_register()` uses a fixed config for OF devices or injects `"tx"`/`"rx"` channel names for non-DT users.
- Dependencies: DMAengine PCM core.
- Integration role: Shared PCM backend for TI CPU DAI drivers such as `davinci-i2s.c` and `davinci-mcasp.c` when EDMA is selected.
- Risks: non-DT path hardcodes channel names and assumes the DMAengine provider matches them.
- Study notes: deliberately modeled after Tegra PCM but simplified to registration only.

## `sources/bpf-next/sound/soc/ti/edma-pcm.h`
- Purpose: Small wrapper header for conditional EDMA PCM registration.
- Important symbols: `edma_pcm_platform_register()` real prototype under `CONFIG_SND_SOC_TI_EDMA_PCM`, inline no-op otherwise.
- Dependencies: Kconfig symbol gating.
- Integration role: lets CPU DAI drivers call the helper unconditionally.
- Risks: when disabled, callers silently get success without a PCM backend, so higher-level build logic must ensure symbol selection is correct.
- Study notes: typical Linux stub-header pattern.
