## `sources/bpf-next/sound/soc/bcm/bcm63xx-pcm-whistler.c`
- Purpose: Broadcom BCM63xx ASoC PCM platform for the Whistler I2S block; owns ALSA PCM callbacks, fixed DMA buffer setup, and the shared IRQ-driven descriptor feed/consume loop.
- Key symbols/config: `bcm63xx_pcm_hardware` limits playback/capture to `S32_LE`, 32-byte alignment, up to 128 KiB buffer; `struct i2s_dma_desc` tracks current descriptor state; `struct bcm63xx_runtime_data` carries pointer state for `bcm63xx_pcm_pointer()`.
- Integration/risks/study: depends on `bcm63xx-i2s.h`, `regmap`, `snd_soc_*`, and a `struct bcm_i2s_priv` supplied by the CPU DAI driver; `pcm_new` stores playback/capture `substream` pointers for the ISR. `trigger()` does not handle `RESUME`/`PAUSE_RELEASE`, ISR assumes substream pointers are valid, and `pointer()` is driven only by IRQ-updated `dma_addr_next`, so missed/late IRQs can skew ALSA position reporting.

## `sources/bpf-next/sound/soc/bcm/cygnus-pcm.c`
- Purpose: Cygnus PCM engine for the Broadcom audio block; programs MMIO ring-buffer registers, unmasks per-port IRQs, and advances ALSA periods from freemark/fullmark interrupts.
- Key symbols/config: large register-offset table for source/destination ring buffers plus ESR/R5F interrupt registers; `ringbuf_set_initial()` encodes playback “full” vs capture “empty” by toggling bit 31; `cygnus_pcm_hw` allows `S16_LE`/`S32_LE`, 256-byte step size, 2-8 periods.
- Integration/risks/study: depends on `cygnus-ssp.h` state (`struct cygnus_audio`, `struct cygnus_aio_port`, `ringbuf_regs`) and is registered from `cygnus_ssp_probe()`. `cygnus_pcm_prepare()` ignores the return from `configure_ringbuf_regs()`, IRQ handlers assume `play_stream`/`capture_stream` are populated for any asserted port, and only start/resume/stop/suspend triggers are implemented.

## `sources/bpf-next/sound/soc/bcm/cygnus-ssp.c`
- Purpose: main Cygnus SSP/SPDIF CPU-DAI driver; parses DT child ports, configures port/MMIO state, manages clocks/PLL selection, and enables/disables playback or capture datapaths.
- Key symbols/config: `INIT_SSP_REGS()` and `pll_predef_mclk[]` map logical ports and supported MCLK outputs; major control paths are `audio_ssp_init_portregs()`, `cygnus_ssp_set_fmt()`, `cygnus_ssp_hw_params()`, `cygnus_set_dai_tdm_slot()`, `cygnus_ssp_set_sysclk()`, and `cygnus_ssp_trigger()`.
- Integration/risks/study: registers DAIs via `devm_snd_soc_register_component()`, then hands PCM work to `cygnus_soc_platform_register()`; depends on `cygnus-ssp.h`, MMIO resources `"aud"`/`"i2s_in"`, platform IRQ, child `reg` values `0..3`, and named clocks `ch%d_audio`. `audio_ssp_init_portregs()` return is ignored, global `active_ports` is bookkeeping only, and port/clock behavior is tightly coupled to child-node ordering and `reg` values.

## `sources/bpf-next/sound/soc/bcm/cygnus-ssp.h`
- Purpose: shared ABI/header for the Cygnus SSP and PCM halves; defines port counts, mode constants, ring-buffer register layouts, per-port state, and exported registration helpers.
- Key symbols/config: `struct ringbuf_regs`, `struct cygnus_ssp_regs`, `struct cygnus_aio_port`, `struct cygnus_audio`; `RINGBUF_REG_PLAYBACK()`/`RINGBUF_REG_CAPTURE()` synthesize register layouts from offset macros supplied by the C files.
- Integration/risks/study: consumed by both `cygnus-ssp.c` and `cygnus-pcm.c`; it is the contract that lets the CPU-DAI side stash runtime objects and the PCM side find MMIO/register assignments. Notable nits: duplicate `extern cygnus_ssp_set_custom_fsync_width()` declaration and the typo `CYGNUS_AUIDO_MAX_NUM_CLKS`.

## `sources/bpf-next/sound/soc/cirrus/Kconfig`
- Purpose: Kconfig entry point for Cirrus EP93xx SoC-audio support in this subtree.
- Key symbols/config: `SND_EP93XX_SOC` selects `SND_SOC_GENERIC_DMAENGINE_PCM`; `SND_EP93XX_SOC_I2S` depends on it; optional `SND_EP93XX_SOC_I2S_WATCHDOG` enables the TX-underflow IRQ workaround and defaults to `y`.
- Integration/risks/study: this file gates whether `ep93xx-pcm.c` and `ep93xx-i2s.c` are built and whether the watchdog path in `ep93xx-i2s.c` is compiled. The watchdog option is behavior-changing, not just diagnostic: it actively resets/refills TX FIFO on underflow.

## `sources/bpf-next/sound/soc/cirrus/Makefile`
- Purpose: build wiring for the EP93xx ASoC pieces.
- Key symbols/config: `snd-soc-ep93xx-y := ep93xx-pcm.o`, `snd-soc-ep93xx-i2s-y := ep93xx-i2s.o`; `obj-$(CONFIG_SND_EP93XX_SOC)` and `obj-$(CONFIG_SND_EP93XX_SOC_I2S)` expose the platform and DAI modules.
- Integration/risks/study: ties directly to the `cirrus/Kconfig` symbols above. The split means the PCM helper can exist independently of the I2S controller object, but `ep93xx-i2s.c` still calls the exported PCM registration helper at probe time.

## `sources/bpf-next/sound/soc/cirrus/ep93xx-i2s.c`
- Purpose: EP93xx I2S CPU-DAI driver; controls clocks, register format/polarity, FIFO enable/disable, and an optional playback underflow watchdog IRQ.
- Key symbols/config: `ep93xx_i2s_enable()/disable()` bracket clock and FIFO state; `ep93xx_i2s_interrupt()` is the watchdog refill path; `ep93xx_i2s_set_dai_fmt()`, `ep93xx_i2s_hw_params()`, and `ep93xx_i2s_set_sysclk()` map ALSA params to register and clock-divisor programming.
- Integration/risks/study: depends on three named clocks (`mclk`, `sclk`, `lrclk`), optional IRQ 0 when watchdog is enabled, and the helper in `ep93xx-pcm.c` for DMAengine PCM registration. The DAI advertises only `S32_LE` (`EP93XX_I2S_FORMATS`) even though `hw_params()` contains `S16_LE`/`S24_LE` cases, and suspend/resume re-enables both directions when the component is active rather than restoring per-stream state.

## `sources/bpf-next/sound/soc/cirrus/ep93xx-pcm.c`
- Purpose: minimal EP93xx PCM platform glue on top of generic DMAengine PCM.
- Key symbols/config: `ep93xx_pcm_hardware` sets 32-byte minimum period, 128 KiB max buffer, 32-entry FIFO; `ep93xx_dmaengine_pcm_config` points generic PCM code at that hardware profile and prealloc size.
- Integration/risks/study: exported `devm_ep93xx_pcm_platform_register()` is called from `ep93xx-i2s.c` probe; the file has no controller-specific interrupt or pointer logic of its own. Risk surface is low here; most behavior is delegated to `snd_dmaengine_pcm`.

## `sources/bpf-next/sound/soc/cirrus/ep93xx-pcm.h`
- Purpose: tiny header exposing the EP93xx PCM platform registration helper.
- Key symbols/config: single prototype `devm_ep93xx_pcm_platform_register(struct device *dev)`.
- Integration/risks/study: included by `ep93xx-i2s.c`; this is the boundary between the EP93xx DAI driver and the generic DMAengine PCM wrapper.

## `sources/bpf-next/sound/soc/codecs/88pm860x-codec.c`
- Purpose: full ASoC codec driver for Marvell 88PM860x audio: two DAIs (PCM/I2S), mixer TLVs, DAPM widgets/routes, bias/power sequencing, mute control, and headset/mic/short-detect IRQ reporting.
- Key symbols/config: `struct pm860x_priv` and `struct pm860x_det` hold clocking, regmap/I2C, and jack state; custom control handlers `snd_soc_get/put_volsw_*` implement sidetone/output gain encoding; event hooks `pm860x_rsync_event()` and `pm860x_dac_event()` synchronize RSYNC-domain writes and DAC mute/unmute sequencing.
- Integration/risks/study: depends on MFD `88pm860x` helpers/regmaps, four IRQ resources from the platform device, and machine drivers calling exported `pm860x_hs_jack_detect()` / `pm860x_mic_jack_detect()`. Important risk: `pm860x_component_handler()` only calls `snd_soc_jack_report()` when a positive bit is present, so unplug/clear transitions are not explicitly reported here; also this file’s local `REG_SHORTS` definition (`0xeb`) disagrees with `PM860X_SHORTS` in the header (`0x3b`).

## `sources/bpf-next/sound/soc/codecs/88pm860x-codec.h`
- Purpose: register map and public interface for the 88PM860x codec driver.
- Key symbols/config: register addresses for PCM/I2S/audio-path control, clock-direction constants, jack-detect bit definitions, and exported helper prototypes for headset/mic jack registration.
- Integration/risks/study: shared with machine/board code that wants the jack-detect helpers or symbolic register names. The visible mismatch `PM860X_SHORTS = 0x3b` vs the C file’s `REG_SHORTS = 0xeb` is the main thing to verify before reusing these constants elsewhere.

## `sources/bpf-next/sound/soc/codecs/Kconfig`
- Purpose: top-level codec-driver Kconfig for the ASoC codec subtree.
- Key symbols/config: `SND_SOC_I2C_AND_SPI` abstracts mixed I2C/SPI buildability; `SND_SOC_ALL_CODECS` is a COMPILE_TEST-oriented umbrella using `imply`; for this workset, `SND_SOC_88PM860X` is the relevant tristate and depends on `MFD_88PM860X`.
- Integration/risks/study: this file controls whether `88pm860x-codec.c` can build at all and documents the bus/select dependencies for hundreds of codecs. Because it relies heavily on `select`, `imply`, and conditional defaults, edits here have cross-subsystem build impact beyond the single codec being studied.

## `sources/bpf-next/sound/soc/codecs/Makefile`
- Purpose: master build map for the codec subtree.
- Key symbols/config: `snd-soc-88pm860x-y := 88pm860x-codec.o` and `obj-$(CONFIG_SND_SOC_88PM860X) += snd-soc-88pm860x.o` are the lines relevant to this codec; the rest follows the kernel’s standard split between composite objects and config-selected modules.
- Integration/risks/study: tightly paired with `codecs/Kconfig`; several conditional blocks force extra objects built-in to avoid mixed built-in/module link failures. For 88PM860X the wiring is simple, but this file is where object naming and config-symbol consistency are enforced.
