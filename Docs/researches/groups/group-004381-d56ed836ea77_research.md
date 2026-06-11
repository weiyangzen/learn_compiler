## `sources/bpf-next/sound/soc/renesas/rz-ssi.c`
- Purpose: ASoC CPU DAI/component driver for Renesas RZ/G2L SSIF-2, supporting I2S playback/capture with DMA when available and PIO fallback otherwise.
- Important symbols: `struct rz_ssi_priv` holds MMIO/clock/reset/IRQ/DMA/full-duplex state; `struct rz_ssi_stream` tracks ALSA substream, DMA ring positions, FIFO size, and transfer function; register helpers (`rz_ssi_reg_*`) centralize bitfield access.
- Core flow: `rz_ssi_dai_hw_params()` validates 16/24/32-bit stereo, caches duplex params, soft-resets, and programs clocks via `rz_ssi_clk_setup()`; `rz_ssi_dai_trigger()` initializes stream state, configures DMA or PIO, prequeues transfers, then calls `rz_ssi_start()`.
- Dependencies/integration: Uses ALSA SoC core, dmaengine, runtime PM, reset control, platform IRQs, and DT-compatible `"renesas,rz-ssi"`; `devm_snd_soc_register_component()` exposes one DAI named `"rz-ssi-dai"`.
- Duplex handling: Hardware can do full duplex but reset/error recovery is shared, so the driver caches identical HW params and synchronizes `TEN`/`REN` start via `dup.one_stream_triggered`.
- Risks/study notes: `rz_ssi_pointer_update()` assumes period-sized DMA completions and buffer positions stay exact; error IRQ path stops, refills, and restarts streams, so underrun/overrun recovery is central to behavior; DMA fallback logic only downgrades after `dmaengine_slave_config()` failure, not on later descriptor failures.

## `sources/bpf-next/sound/soc/renesas/sh7760-ac97.c`
- Purpose: Minimal SH7760 machine driver wiring HAC CPU DAI, generic AC97 codec, and `"sh7760-pcm-audio"` platform into a single `soc-audio` device.
- Important symbols: `SND_SOC_DAILINK_DEFS(ac97)` defines CPU/codec/platform triplet; `sh7760_ac97_soc_machine` is the static `snd_soc_card`.
- Dependencies/integration: Directly touches SoC pinmux register `IPSEL` with `__raw_readw/__raw_writew` before registering the card device.
- Integration role: This is board/machine glue, not a controller driver; it relies on separately provided CPU/codec/platform drivers named in the dailink.
- Risks/study notes: Hard-coded pinmux MMIO and legacy `platform_device_alloc("soc-audio")` reflect older ASoC patterns; no DT parsing or cleanup of pinmux state on exit.

## `sources/bpf-next/sound/soc/renesas/siu.h`
- Purpose: Shared firmware/layout/API header for Renesas SH7343/SH7722 SIU driver stack, usable by kernel code and firmware-building userspace.
- Important symbols: Memory layout constants for PRAM/XRAM/YRAM, `struct siu_spb_param`, `struct siu_firmware`, kernel-only `struct siu_info`, `struct siu_stream`, `struct siu_port`.
- Dependencies/integration: Kernel section pulls in dmaengine, SuperH DMA (`sh_dma.h`), interrupt/MMIO, and ALSA headers; exports `siu_component`, `siu_i2s_data`, `siu_ports`, `siu_init_port()`, `siu_free_port()`.
- Register model: Defines SIU register indices as `u32` offsets for raw MMIO access via `siu_write32()/siu_read32()`.
- Risks/study notes: Global state (`siu_i2s_data`, `siu_ports`) means the implementation is not naturally multi-instance-safe; firmware struct layout is ABI-relevant because `siu_dai.c` memcpy-loads binary firmware directly into this shape.

## `sources/bpf-next/sound/soc/renesas/siu_dai.c`
- Purpose: SIU DAI/control-side driver: initializes SIU/SPB firmware execution, port format/clocking, and mixer controls for playback/capture volume.
- Important symbols: `siu_flags[]` maps per-port IFCTL bit patterns for I2S/PCM/SPDIF; `siu_dai_spbstart()` loads PRAM/XRAM/YRAM firmware state into MMIO; `siu_dai_set_fmt()` and `siu_dai_set_sysclk()` configure interface mode and parent clocks.
- Dependencies/integration: Depends on firmware file `siu_spb.bin`, global `siu_i2s_data`, and `siu_component` from `siu_pcm.c`; platform driver name is `"siu-pcm-audio"`.
- Control path: `siu_init_port()` allocates `siu_port` and registers playback/capture ALSA mixer controls; `siu_dai_prepare()` starts SPB only once per active port and tracks active directions with `play_cap`.
- Risks/study notes: Firmware data is copied from `request_firmware()` and then mutated in-place for SPB selection; SPDIF support is deliberately disabled despite bit definitions; `siu_i2s_data` being global again limits scalability and makes sequencing between PCM and DAI code important.

## `sources/bpf-next/sound/soc/renesas/siu_pcm.c`
- Purpose: SIU PCM/DMA engine driver handling ALSA open/close/prepare/trigger/pointer and period-by-period DMA submission through workqueues.
- Important symbols: `siu_ports[]` global port table; `siu_io_work()` submits next DMA transfer for current period; `siu_dma_tx_complete()` advances `cur_period`, reschedules work, and notifies ALSA with `snd_pcm_period_elapsed()`.
- Dependencies/integration: Uses SuperH DMA engine filtering with `struct sh_dmae_slave`, SIU register bits from `siu.h`, and exports `siu_component` consumed by `siu_dai.c`.
- Buffer model: Only period-granularity progress is tracked; `siu_pcm_pointer_dma()` reports position from `cur_period`, not in-period residue.
- Integration role: `siu_pcm_new()` allocates the single usable SIU port per platform device, initializes work items, and managed DMA buffers; DAI-side prepare/start logic relies on the `rw_flg` state maintained here.
- Risks/study notes: DMA descriptors are recreated every period from worker context; `rw_flg` is a simple flag without explicit locking; `siu_pcm_stmread_start()` rejects very large `xfer_cnt`, suggesting hardware/descriptor width assumptions.

## `sources/bpf-next/sound/soc/renesas/ssi.c`
- Purpose: Older SuperH SSI CPU DAI driver for SH7760/SH7780, exposing simplex I2S/TDM-ish capabilities with direct register programming and DMA enable bits.
- Important symbols: Global `ssi_cpu_data[]` hard-codes MMIO bases per SoC; `ssi_hw_params()` derives channel count, DWL, and SWL into `SSICR`; `ssi_set_fmt()` encodes I2S/left/right-justified, gating, inversion, and master/slave bits.
- Dependencies/integration: Pure register-level driver with static MMIO addresses and no DT/probe resources; registered as platform driver `"sh4-ssi-dai"` and component `"sh4-ssi"`.
- Integration role: Provides one or two DAIs (`ssi-dai.0`, optionally `.1`) used by separate machine/platform PCM pieces.
- Risks/study notes: No locking around `inuse` or register access; comments explicitly state full duplex is impossible on this hardware; `ssi_set_clkdiv()`/`ssi_set_sysclk()` just cache/program dividers and assume external board-level clock correctness.

## `sources/bpf-next/sound/soc/rockchip/Kconfig`
- Purpose: Build-time menu for Rockchip ASoC controller and machine drivers.
- Important symbols/configuration: Controller configs include `SND_SOC_ROCKCHIP_I2S`, `..._I2S_TDM`, `..._PDM`, `..._SAI`, `..._SPDIF`; board drivers include `..._MAX98090`, `..._RT5645`, `RK3288_HDMI_ANALOG`, `RK3399_GRU_SOUND`.
- Dependencies: Common dependency is `HAVE_CLK`; several machine drivers depend on `I2C`, `GPIOLIB`, `SPI`, or codec-specific symbols and select required codec/controller drivers.
- Integration role: Encodes which modules can be built and auto-selects `SND_SOC_GENERIC_DMAENGINE_PCM` or codec helpers where needed.
- Risks/study notes: This subset shows SAI support is intended but implementation file is not included here; machine-driver selects imply tight coupling to particular codec ecosystems.

## `sources/bpf-next/sound/soc/rockchip/Makefile`
- Purpose: Kernel object wiring for Rockchip ASoC drivers.
- Important symbols/configuration: Maps config symbols to controller objects (`rockchip_i2s.o`, `rockchip_i2s_tdm.o`, `rockchip_pdm.o`, `rockchip_sai.o`, `rockchip_spdif.o`) and machine drivers (`rockchip_max98090.o`, `rockchip_rt5645.o`, `rk3288_hdmi_analog.o`, `rk3399_gru_sound.o`).
- Dependencies/integration: Reflects Kconfig names exactly; indicates each controller builds as a single-object module, not a split core/helpers module.
- Study notes: Presence of `rockchip_sai.o` and `rockchip_spdif.o` in build rules but absence from the prompt means no inference should be made about their implementation.

## `sources/bpf-next/sound/soc/rockchip/rk3288_hdmi_analog.c`
- Purpose: RK3288 machine driver combining one external analog codec and one HDMI audio codec on a single CPU I2S controller.
- Important symbols: `rk_hw_params()` selects MCLK families (12.288/24.576/11.2896 MHz) by sample rate and programs both CPU and codec sysclks; `rk_init()` optionally enables headphone jack GPIO detection; DAPM widgets expose `"Analog"` and `"HDMI"`.
- Dependencies/integration: Parses DT properties `rockchip,model`, `rockchip,audio-codec`, `rockchip,i2s-controller`, optional `rockchip,hp-det-gpios`, `rockchip,hp-en`, and routing.
- Integration role: Fills `rk_dailink` with runtime-resolved codec DAI name via `snd_soc_get_dai_name()` and registers the `snd_soc_card`.
- Risks/study notes: Uses global static card/dailink/jack objects, so multiple instances would share mutable state; jack GPIO setup ignores return values from `snd_soc_card_jack_new_pins()`/`snd_soc_jack_add_gpios()`.

## `sources/bpf-next/sound/soc/rockchip/rk3399_gru_sound.c`
- Purpose: Flexible RK3399 Gru machine driver that instantiates multiple dai_links dynamically based on codec nodes present in DT: DP, DA7219, DMIC, MAX98357A, RT5514, and RT5514 DSP.
- Important symbols: `rockchip_dais[]` is the template link table; `rockchip_sound_of_parse_dais()` selects links/routes by codec compatibility and CPU phandles; per-codec `*_hw_params()` routines manage MCLK/sysclk/PLL policy.
- Dependencies/integration: Uses codec-specific APIs from `da7219.h` and `rt5514.h`, DT properties `rockchip,cpu`, `rockchip,codec`, and optional `dmic-wakeup-delay-ms`.
- Integration role: Builds one `snd_soc_card` at probe, adds DAPM widgets/routes matching detected codecs, and initializes headset/DP jack detection where relevant.
- Risks/study notes: Uses shared static `rockchip_sound_card` and global jack objects; `rockchip_sound_codec_node_match()` additionally checks bus type for RT5514 to distinguish I2C codec vs SPI DSP node; missing phandle cleanup is acceptable with OF core ownership here but static mutable templates deserve attention.

## `sources/bpf-next/sound/soc/rockchip/rockchip_i2s.c`
- Purpose: Main Rockchip I2S controller driver with regmap-backed register access, DMAengine PCM hookup, runtime PM, and optional GRF/pinctrl integration.
- Important symbols: `struct rk_i2s_dev` stores clocks, regmaps, DMA data, tx/rx coordination flags, and optional pinctrl states; `rockchip_i2s_set_fmt()`, `rockchip_i2s_hw_params()`, and `rockchip_i2s_trigger()` implement DAI behavior.
- Dependencies/integration: Requires `i2s_hclk`, `i2s_clk`, MMIO resource, dma-names in DT, and optionally `rockchip,grf` for IO-direction programming plus `bclk_on`/`bclk_off` pinctrl states; registers generic DMAengine PCM.
- Transfer control: `rockchip_snd_txctrl()`/`rockchip_snd_rxctrl()` intentionally start both TX and RX state machines together and only clear FIFOs when both sides are stopped.
- Configuration behavior: DAI capabilities are built dynamically in `rockchip_i2s_init_dai()` from DT dma-names and optional `rockchip,playback-channels` / `rockchip,capture-channels`.
- Risks/study notes: `pm_runtime_get_sync()` return in `set_fmt()` is not checked before register writes; symmetric-rate handling flips `I2S_CKR_TRCM` based on both DAI and link flags; GRF channel-direction programming is derived from TX channel count only.

## `sources/bpf-next/sound/soc/rockchip/rockchip_i2s.h`
- Purpose: Register and bitfield definitions for the Rockchip I2S controller used by both controller and machine drivers.
- Important symbols: Encodes `TXCR`, `RXCR`, `CKR`, `DMACR`, interrupt, transfer, clear, channel-count, and IO-direction fields, plus register offsets like `I2S_TXCR`, `I2S_RXDR`.
- Dependencies/integration: Consumed directly by `rockchip_i2s.c` and included by several machine drivers for shared constants.
- Study notes: Macro naming reflects transmit/receive symmetry; `I2S_IO_*` encodings are ABI-critical for GRF writes and differ from the TDM header’s values.

## `sources/bpf-next/sound/soc/rockchip/rockchip_i2s_tdm.c`
- Purpose: Newer Rockchip I2S/TDM controller driver supporting separate TX/RX mclks, TDM slots, path multiplexing, GRF-based clock routing, and reset-assisted synchronized duplex.
- Important symbols: `struct rk_i2s_tdm_dev` holds clocks, resets, regmap, path routing, TRCM mode, frame width, and refcount; `rockchip_i2s_tdm_set_fmt()`, `rockchip_i2s_tdm_hw_params()`, `rockchip_dai_tdm_slot()`, and `rockchip_i2s_tdm_trigger()` are the key DAI ops.
- Dependencies/integration: Uses DT match data for SoC-specific GRF init (`px30`, `rk1808`, `rk3308`, `rk3568`, `rv1126`), optional `rockchip,grf`, reset lines `tx-m`/`rx-m`, `mclk_tx`, `mclk_rx`, `hclk`, and DMA names.
- Synchronization model: When `clk_trcm` requests shared TX/RX clocks, `rockchip_snd_txrxctrl()` maintains a `refcount` and resets both sides together to align LRCK; fallback non-TRCM mode drives TX and RX independently.
- Path routing: `rockchip_i2s_tdm_*_path_prepare()` parses four-entry `rockchip,i2s-tx-route` / `rockchip,i2s-rx-route` arrays and writes per-lane path selectors.
- Risks/study notes: `common_soc_init()` is only meaningful when non-default TRCM is selected and a GRF exists; io-multiplex logic caps combined usable channels at 10; reset sequencing is explicitly described as race-prone but acceptable absent an atomic bulk reset API.

## `sources/bpf-next/sound/soc/rockchip/rockchip_i2s_tdm.h`
- Purpose: Register/bitfield header for Rockchip I2S/TDM controllers, extending plain I2S definitions with TDM slot/path/clock-div routing and SoC-specific GRF hiword-update macros.
- Important symbols: Adds `I2S_TXCR_PATH*`, `I2S_RXCR_PATH*`, `I2S_TDM_TXCR`, `I2S_TDM_RXCR`, `I2S_CLKDIV`, `TDM_*` helpers, and GRF configuration macros like `RK3308_I2S0_CLK_TXONLY`.
- Dependencies/integration: Directly consumed by `rockchip_i2s_tdm.c`; `HIWORD_UPDATE()` uses `FIELD_PREP_WM16_CONST` from `<linux/hw_bitfield.h>`.
- Study notes: IO-direction encodings differ from non-TDM I2S header because this controller’s GRF semantics are different; GRF macros are effectively ABI for DT-compatible SoCs.

## `sources/bpf-next/sound/soc/rockchip/rockchip_max98090.c`
- Purpose: Rockchip machine driver variants for boards using MAX98090 analog audio, HDMI audio, or both, plus optional TS3A227E headset detection.
- Important symbols: Three static `snd_soc_card` definitions select analog-only, HDMI-only, or combined topologies; `rk_aif1_hw_params()` sets CPU/codec sysclks by sample-rate family; `rk_98090_headset_init()` enables headset jack/button detection through `ts3a227e_enable_jack_detect()`.
- Dependencies/integration: Parses DT phandles `rockchip,i2s-controller`, `rockchip,audio-codec`, `rockchip,hdmi-codec`, optional `rockchip,headset-codec`, and card name `rockchip,model`.
- Integration role: Machine layer only; relies on Rockchip I2S CPU DAI and external codec drivers, and registers HDMI jack if HDMI codec is present.
- Risks/study notes: Many globals (`headset_jack`, cards, dailinks, aux dev) are mutable and shared; `rk_aif1_startup()` forces period size exactly 240 due to PL330 stress-testing issues, which is a notable platform constraint.

## `sources/bpf-next/sound/soc/rockchip/rockchip_pdm.c`
- Purpose: Rockchip PDM capture controller driver with sample-rate-dependent clock programming, decimation/filter setup, DMAengine capture, and version-specific behavior.
- Important symbols: `struct rk_pdm_dev` stores clocks/regmap/reset/version; helper tables `clkref[]` and `ds_ratio[]` drive `get_pdm_clk()` and `get_pdm_ds_ratio()`; `rockchip_pdm_hw_params()` configures clocks, filters, sample width, path enables, and DMA level.
- Dependencies/integration: Requires `pdm_clk`, `pdm_hclk`, MMIO resource, and for RK3308-like variants a `"pdm-m"` reset; runtime PM and generic DMAengine PCM are used.
- Version handling: DT match data selects `RK_PDM_RK3229`, `RK_PDM_RK3308`, or `RK_PDM_RV1126`; newer variants program fractional divider fields and may reset the block if divider settings change.
- Path mapping: Optional `rockchip,path-map` rewires four PDM input paths into hardware lanes via `PDM_CLK_CTRL`.
- Risks/study notes: Playback path is effectively unsupported (`hw_params()` returns early for playback, DAI only advertises capture); `rockchip_pdm_remove()` unconditionally disables both clocks after possibly calling runtime suspend, which deserves care when auditing balance.

## `sources/bpf-next/sound/soc/rockchip/rockchip_pdm.h`
- Purpose: Register and bitfield definitions for the Rockchip PDM controller.
- Important symbols: Defines control registers (`PDM_CTRL0/1`, `PDM_CLK_CTRL`, `PDM_DMA_CTRL`, etc.), path and sample-rate fields, HPF settings, DMA thresholds, and RX start/clear bits.
- Dependencies/integration: Used by `rockchip_pdm.c`; several macros encode hardware ABI for version-specific clock/filter programming.
- Study notes: `PDM_CLK_CTRL` carries both path-map and decimation/clocking fields, so callers must update masks carefully to avoid clobbering routing.

## `sources/bpf-next/sound/soc/rockchip/rockchip_rt5645.c`
- Purpose: Rockchip machine driver for boards using an RT5645/RT5650 codec on an I2S controller with headset jack detection.
- Important symbols: `rk_aif1_hw_params()` selects standard audio MCLKs and programs both CPU and codec DAIs; `rk_init()` creates headset jack/button reporting and passes the jack to `rt5645_set_jack_detect()`.
- Dependencies/integration: DT properties `rockchip,audio-codec`, `rockchip,i2s-controller`, and `rockchip,model`; depends on external RT5645 codec driver symbols.
- Integration role: Single-link machine card exposing headphone/speaker/headset/int-mic DAPM widgets and routes.
- Risks/study notes: Probe manually `of_node_put()`s phandles on failure/remove because it stores them in static dailink structures; like other machine drivers here, global card/dailink objects make multi-instance behavior questionable.
