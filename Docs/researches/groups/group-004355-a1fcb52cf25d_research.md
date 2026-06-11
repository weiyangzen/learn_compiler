## `sources/bpf-next/sound/soc/fsl/fsl_xcvr.h`
- Purpose: pure register-definition header for the NXP XCVR ALSA SoC DAI driver; encodes modes (`SPDIF/ARC/eARC`), MMIO offsets, FIFO sizing, interrupt bits, PHY/PLL control, channel-status fields, and GP PLL register maps.
- Important symbols: `FSL_XCVR_EXT_CTRL_*` reset/DMA/FIFO watermark helpers, `FSL_XCVR_IRQ_*` interrupt sources and `FSL_XCVR_IRQ_EARC_ALL` aggregate mask, RX/TX datapath control bitfields, PHY/PLL register offsets, and channel-status sample-rate/channel-count encodings.
- Dependencies/integration: relies on kernel bit helpers like `BIT()` and `GENMASK()`; intended to be consumed by implementation files that program the XCVR block and its PHY/PLL sub-blocks.
- Risks/study notes: this file is ABI-critical for MMIO programming; mistakes in shift/mask macros would silently misprogram hardware. There are many parallel register namespaces (`*_SET/CLR/TOG`, RX vs TX, core vs PHY vs GP PLL), so call sites need careful bank selection.

## `sources/bpf-next/sound/soc/fsl/imx-audio-rpmsg.c`
- Purpose: RPMsg transport-side driver that binds audio RPMsg channels and spawns two platform devices: one for the PCM/RPMsg backend and one for the machine driver.
- Important symbols: `struct imx_audio_rpmsg`, `imx_audio_rpmsg_cb()` for incoming message dispatch, `imx_audio_rpmsg_probe()/remove()`, and RPMsg id table entries `rpmsg-audio-channel` / `rpmsg-micfil-channel`.
- Dependencies/integration: depends on `imx-pcm-rpmsg.h` message structures and `platform_device_register_data()` to bridge from RPMsg to ASoC platform drivers.
- Risks/study notes: callback assumes `platform_get_drvdata(rpmsg_pdev)` is ready once `rpmsg_pdev` exists; errors during one platform-device registration do not unwind the other. Period notifications update shared state under per-direction spinlocks and then invoke stored callbacks.

## `sources/bpf-next/sound/soc/fsl/imx-audmix.c`
- Purpose: ASoC machine driver that constructs front-end/back-end DPCM links around the NXP AUDMIX block plus SAI endpoints.
- Important symbols: `imx_audmix_fe_startup()`, `imx_audmix_fe_hw_params()`, `imx_audmix_be_hw_params()`, the `name[][3]` table, and `imx_audmix_probe()` dynamic link/route construction.
- Dependencies/integration: uses OF `dais` phandles from the AUDMIX parent, `fsl_audmix.h` limits such as `FSL_AUDMIX_MAX_DAIS` and `FSL_AUDMIX_FORMATS`, and `fsl_sai.h` clock ID `FSL_SAI_CLK_MAST1`.
- Risks/study notes: the probe hardcodes a 3-column naming matrix and expects exactly `FSL_AUDMIX_MAX_DAIS` DT entries; the last parsed DAI is repurposed for capture/output routing, so ordering matters. FE hw_params forces DSP_A, TDM 8x32, and clock direction rules from the datasheet.

## `sources/bpf-next/sound/soc/fsl/imx-audmux.c`
- Purpose: low-level i.MX AUDMUX driver that exposes port configuration helpers, optional debugfs register views, DT default programming, and suspend/resume register save/restore.
- Important symbols: global `audmux_clk`, `audmux_base`, `regcache`, exported `imx_audmux_v1_configure_port()` / `imx_audmux_v2_configure_port()`, `imx_audmux_parse_dt_defaults()`, and `imx_audmux_pm`.
- Dependencies/integration: uses `imx-audmux.h` register macros/bindings, OF compatibles `fsl,imx21-audmux` and `fsl,imx31-audmux`, and is consumed by board/machine drivers like `imx-es8328` and `imx-sgtl5000`.
- Risks/study notes: state is global, so the code assumes one active AUDMUX instance/type. DT parsing treats `fsl,port-config` as a flat list and uses `-EOVERFLOW` as loop terminator from indexed property reads; that behavior is worth checking when studying OF helpers.

## `sources/bpf-next/sound/soc/fsl/imx-audmux.h`
- Purpose: public header exposing AUDMUX configuration entry points and importing DT binding constants.
- Important symbols: `imx_audmux_v1_configure_port()`, `imx_audmux_v2_configure_port()`, and inclusion of `<dt-bindings/sound/fsl-imx-audmux.h>`.
- Dependencies/integration: machine drivers include this header to program internal/external port routing before card registration.
- Risks/study notes: API is thin and untyped beyond raw register words, so callers must know port numbering semantics and target AUDMUX generation.

## `sources/bpf-next/sound/soc/fsl/imx-card.c`
- Purpose: generic i.MX machine driver that parses a DT-described card topology and applies codec-specific clocking/channel/rate constraints for several AKM/CS/WM codecs, including ASRC front-end/back-end cases.
- Important symbols: codec tables (`ak4458_fs_mul`, `ak5558_tdm_fs_mul`, etc.), helpers `format_is_dsd()`, `format_is_tdm()`, `akcodec_get_mclk_rate()`, `imx_aif_hw_params()`, `imx_aif_startup()`, `be_hw_params_fixup()`, and `imx_card_parse_of()/probe()`.
- Dependencies/integration: depends on ASoC graph/simple-card parsing helpers, `fsl_sai.h` for SAI sysclk IDs, DT child nodes named `cpu` / `codec`, optional ASRC properties, and codec DAI names to infer `enum codec_type`.
- Risks/study notes: `plat_data->type` is inferred from string comparisons on codec DAI names, so name drift breaks codec-specific behavior. The code mutates the global `ak4497_fs_mul` table at runtime for certain SAI configurations, which is subtle shared state. Startup uses static constraint structs, so review for concurrency assumptions if multiple links open simultaneously.

## `sources/bpf-next/sound/soc/fsl/imx-es8328.c`
- Purpose: board-style machine driver for an i.MX + ES8328 design, including AUDMUX routing and optional headset jack GPIO detection.
- Important symbols: `struct imx_es8328_data`, `imx_es8328_dai_init()`, static jack GPIO/pin arrays, DAPM widgets/controls, and `imx_es8328_probe()`.
- Dependencies/integration: requires DT `mux-int-port`, `mux-ext-port`, `ssi-controller`, and `audio-codec`; programs AUDMUX via `imx_audmux_v2_configure_port()` and registers a single-link ASoC card.
- Risks/study notes: port numbering is converted from 1-based DT to 0-based AUDMUX API. The driver uses a global `headset_jack`, so multiple instances would share jack state.

## `sources/bpf-next/sound/soc/fsl/imx-hdmi.c`
- Purpose: HDMI machine driver for i.MX audio links, covering HDMI output or input and optional SII902x left-justified framing.
- Important symbols: `struct cpu_priv`, `struct imx_hdmi_data`, `imx_hdmi_hw_params()`, `imx_hdmi_init()` jack setup, and `imx_hdmi_probe()`.
- Dependencies/integration: uses `sound/hdmi-codec.h`, `fsl_sai.h` sysclk IDs for SAI CPUs, DT booleans `hdmi-out` / `hdmi-in`, and static codec device names `hdmi-audio-codec.1/.2`.
- Risks/study notes: probe rejects both/neither direction flags. `imx_hdmi_hw_params()` hardcodes 2 slots and computes sysclk as `8 * slot_width * rate`; comments call this “256 or 192 * rate”, so studying the exact ratio/path in attached CPU DAIs is important.

## `sources/bpf-next/sound/soc/fsl/imx-pcm-dma.c`
- Purpose: thin PCM DMA registration helper for i.MX using the generic DMAengine PCM layer.
- Important symbols: local DMA channel `filter()`, static `imx_dmaengine_pcm_config`, and exported `imx_pcm_dma_init()`.
- Dependencies/integration: depends on `imx-pcm.h`, `imx_dma_is_general_purpose()`, and `devm_snd_dmaengine_pcm_register()`.
- Risks/study notes: intentionally minimal; channel suitability hinges on the `compat_filter_fn` attaching `chan->private = param`, so board/CPU DAI DMA data must be correct.

## `sources/bpf-next/sound/soc/fsl/imx-pcm-fiq.c`
- Purpose: alternative PCM backend using FIQ plus an hrtimer instead of DMAengine, tightly coupled to the i.MX SSI FIQ handler ABI.
- Important symbols: `struct imx_pcm_runtime_data`, `snd_hrtimer_callback()`, `snd_imx_pcm_prepare()/trigger()/pointer()`, `snd_imx_pcm_new()`, and exported `imx_pcm_fiq_init()/exit()`.
- Dependencies/integration: depends on ARM FIQ APIs, globals from `imx-ssi.h`/SSI FIQ assembly (`imx_ssi_fiq_*` symbols), and `imx-pcm.h` buffer-size constants.
- Risks/study notes: comments explicitly say `IMX_SSI_DMABUF_SIZE` must not change because the FIQ handler depends on it. This path uses raw FIQ register conventions (`ARM_r8`, `ARM_r9`) and global IRQ/FIQ state, so it is architecture- and implementation-sensitive.

## `sources/bpf-next/sound/soc/fsl/imx-pcm-rpmsg.c`
- Purpose: PCM component that proxies ALSA stream control and buffer state over RPMsg to a remote M core, with ordered workqueue dispatch and low-power-audio handling.
- Important symbols: `imx_rpmsg_pcm_send_message()`, workqueue insertion/worker logic, PCM ops (`open/close/hw_params/trigger/pointer/ack/prepare`), suspend/resume handlers, and `imx_rpmsg_pcm_probe()`.
- Dependencies/integration: uses `imx-pcm-rpmsg.h` protocol/state, `fsl_rpmsg.h` for shared transport properties, ALSA component registration, and a parent `rpmsg_device`.
- Risks/study notes: queue-full handling drops messages and reports `-EPIPE`; the ring indices intentionally start offset (`work_write_index = 1`) and use equality as “full”, so the queue implementation deserves careful review. Many calls ignore `send_message()` return values, especially hw_params/open/suspend/resume. LPA mode changes suspend semantics and uses delayed period notifications via timers.

## `sources/bpf-next/sound/soc/fsl/imx-pcm-rpmsg.h`
- Purpose: protocol and state header for the i.MX audio RPMsg transport, including on-wire message layout, command IDs, response codes, PCM/RPMsg shared structs, and runtime bookkeeping.
- Important symbols: `TX_*` / `RX_*` command enums, `MSG_TYPE_A/B/C`, packed `struct rpmsg_head`, `param_s`, `param_r`, `rpmsg_msg`, `work_of_rpmsg`, `stream_timer`, and `rpmsg_info`.
- Dependencies/integration: included by both RPMsg transport and machine/platform glue; depends on PM QoS, workqueues, timers, and DMAengine PCM types.
- Risks/study notes: this is protocol ABI. The documentation block and struct layouts must stay consistent with remote firmware. There are visible typos (`IMX_RMPSG_*`, “actully”, “numver”) but the constants themselves are what matter.

## `sources/bpf-next/sound/soc/fsl/imx-pcm.h`
- Purpose: common i.MX PCM helper header exposing DMA/FIQ init APIs and shared buffer-size constants.
- Important symbols: `IMX_SSI_DMABUF_SIZE`, `IMX_DEFAULT_DMABUF_SIZE`, `struct imx_pcm_fiq_params`, and config-gated inline stubs for `imx_pcm_dma_init()` / `imx_pcm_fiq_init()/exit()`.
- Dependencies/integration: included by SSI/PCM backends; ties FIQ init to DMA params structures from DMAengine ASoC.
- Risks/study notes: `IMX_SSI_DMABUF_SIZE` is part of the FIQ contract, not just a tunable default.

## `sources/bpf-next/sound/soc/fsl/imx-rpmsg.c`
- Purpose: machine driver for RPMsg-backed audio cards, pairing a CPU DAI with an optional local codec while supporting low-power-audio suspend behavior.
- Important symbols: `struct imx_rpmsg`, `imx_rpmsg_hw_params()`, `imx_rpmsg_late_probe()`, and `imx_rpmsg_probe()`.
- Dependencies/integration: depends on the RPMsg PCM platform name supplied by the CPU node/platform data, optional `audio-codec` phandle, reserved memory setup, and `imx-pcm-rpmsg.h`.
- Risks/study notes: `late_probe()` mutates the codec driver’s `pm` pointer globally after copying it into static `lpa_pm`; that is invasive and potentially affects all users of that codec driver. Probe temporarily overwrites `card.dev->of_node` with the CPU node to reuse common OF parsers.

## `sources/bpf-next/sound/soc/fsl/imx-sgtl5000.c`
- Purpose: board-style machine driver for i.MX + SGTL5000, including AUDMUX routing and codec MCLK setup.
- Important symbols: `struct imx_sgtl5000_data`, `imx_sgtl5000_dai_init()`, widget list, and `imx_sgtl5000_probe()/remove()`.
- Dependencies/integration: requires DT `mux-int-port`, `mux-ext-port`, `ssi-controller`, `audio-codec`; uses `imx_audmux_v2_configure_port()` and codec clock from the SGTL5000 device.
- Risks/study notes: clock ownership is manual (`clk_get`/`clk_put`) rather than devm-managed. Probe defers if SSI or codec device is not ready and performs AUDMUX routing before those lookups complete.

## `sources/bpf-next/sound/soc/fsl/imx-ssi.h`
- Purpose: register and bitfield header for the i.MX SSI controller plus the `struct imx_ssi` software state shared with PCM backends.
- Important symbols: SSI register offsets/bit definitions, divider helpers (`SSI_STCCR_*`, `SSI_SRCCR_*`), FIFO bits, `DRV_NAME`, and `struct imx_ssi` fields for clocks, DMA params, and optional FIQ plumbing.
- Dependencies/integration: consumed by SSI implementation and FIQ PCM code; pulls in DMAengine and `imx-pcm.h`.
- Risks/study notes: this is hardware-programming ABI similar to `fsl_xcvr.h`; multiple helper macros encode bit positions directly, so call sites must match exact register semantics.

## `sources/bpf-next/sound/soc/fsl/lpc3xxx-i2s.c`
- Purpose: LPC32xx/LPC3xxx CPU DAI driver for an I2S controller with DMAengine-backed playback/capture.
- Important symbols: clock-divider search `__lpc3xxx_find_clkdiv()`, DAI ops (`startup/shutdown/set_sysclk/set_fmt/hw_params/trigger`), `lpc3xxx_i2s_dai_driver`, and `lpc32xx_i2s_probe()`.
- Dependencies/integration: uses `lpc3xxx-i2s.h` register definitions/state, regmap MMIO access, a clock, and registers PCM support via `lpc3xxx_pcm_register()`.
- Risks/study notes: divider search is brute-force over 255x255 combinations and works on reduced-by-100 integer math, so rounding behavior matters. The driver only accepts I2S format with bus/provider mode `BP_FP`.

## `sources/bpf-next/sound/soc/fsl/lpc3xxx-i2s.h`
- Purpose: private header for the LPC3xxx I2S driver and PCM registration helper.
- Important symbols: `struct lpc3xxx_i2s_info`, register offsets, and many `FIELD_PREP`-based register encodings for DAO/DAI/DMA/IRQ fields.
- Dependencies/integration: consumed by `lpc3xxx-i2s.c` and `lpc3xxx-pcm.c`; depends on regmap and DMAengine DAI types.
- Risks/study notes: macro correctness is important because most register programming in the C file uses these symbolic encodings directly.

## `sources/bpf-next/sound/soc/fsl/lpc3xxx-pcm.c`
- Purpose: DMAengine PCM registration layer for LPC3xxx I2S, with ALSA hardware limits and PL08x DMA filter wiring.
- Important symbols: `lpc3xxx_pcm_hardware`, `lpc3xxx_dmaengine_pcm_config`, component `lpc3xxx_soc_platform_driver`, and exported `lpc3xxx_pcm_register()`.
- Dependencies/integration: pairs with `lpc3xxx-i2s.c`; depends on `pl08x_filter_id` and DMAengine PCM APIs.
- Risks/study notes: format mask is broader than the CPU DAI formats, so actual usable formats are constrained by the DAI side as well.

## `sources/bpf-next/sound/soc/fsl/mpc5200_dma.c`
- Purpose: shared DMA-backed PCM component for MPC5200 PSC audio, managing BestComm tasks, PSC FIFO/error interrupts, fixed DMA buffers, and period accounting.
- Important symbols: `psc_dma_status_irq()`, `psc_dma_bcom_enqueue_next_buffer()`, `psc_dma_bcom_irq()`, `psc_dma_trigger()`, PCM ops (`open/close/pointer/pcm_new`), and exported `mpc5200_audio_dma_create()/destroy()`.
- Dependencies/integration: depends on BestComm APIs, MPC52xx PSC register structs, and `mpc5200_dma.h`; reused by both AC97 and I2S PSC drivers.
- Risks/study notes: queue management assumes callers only enqueue when space is available. Resource allocation is partly manual (`kzalloc_obj`, `request_irq`) and cleanup is centralized in destroy/error paths, so studying partial-failure handling is worthwhile.

## `sources/bpf-next/sound/soc/fsl/mpc5200_dma.h`
- Purpose: private header defining MPC5200 PSC DMA stream/device state and helper prototypes.
- Important symbols: `struct psc_dma_stream`, `struct psc_dma`, `to_psc_dma_stream()`, and create/destroy declarations.
- Dependencies/integration: shared by the MPC5200 DMA core and PSC AC97/I2S front-ends.
- Risks/study notes: stream state includes both PCM runtime bookkeeping and AC97 slot state, reflecting the shared DMA core design.

## `sources/bpf-next/sound/soc/fsl/mpc5200_psc_ac97.c`
- Purpose: AC97 CPU DAI driver layered on the MPC5200 PSC DMA core, including AC97 bus read/write/reset operations and analog/digital DAI definitions.
- Important symbols: global `psc_dma`, bus ops `psc_ac97_read()/write()/cold_reset()/warm_reset()`, hw_params helpers for analog/digital slots, `psc_ac97_trigger()`, and `psc_ac97_of_probe()/remove()`.
- Dependencies/integration: depends on `mpc5200_audio_dma_create()`, AC97 core ops registration, MPC52xx PSC AC97 registers, and a static two-DAI component (`.0` analog, `.1` SPDIF/aux).
- Risks/study notes: the file-level static `psc_dma` means only one device is realistically supported. Bus transactions use timeout polling and direct register sequencing; studying reset order is important for hardware bring-up.

## `sources/bpf-next/sound/soc/fsl/mpc5200_psc_i2s.c`
- Purpose: I2S CPU DAI driver for MPC5200 PSC in codec/I2S mode, built on the shared DMA component.
- Important symbols: `PSC_I2S_RATES`, `PSC_I2S_FORMATS`, `psc_i2s_hw_params()`, `psc_i2s_set_sysclk()`, `psc_i2s_set_fmt()`, and `psc_i2s_of_probe()/remove()`.
- Dependencies/integration: depends on `mpc5200_audio_dma_create()`, PSC SICR register programming, and one registered DAI `mpc5200-psc-i2s.0`.
- Risks/study notes: only clock-slave operation is accepted by `set_sysclk()`, and `set_fmt()` accepts only plain `SND_SOC_DAIFMT_I2S`. Probe contains extra synchronization logic around frame sync due to documented DMA errata.

## `sources/bpf-next/sound/soc/fsl/p1022_ds.c`
- Purpose: machine driver for the Freescale P1022DS board, wiring SSI, codec, DMA channels, and GUTS pinmux/dmamux programming.
- Important symbols: `guts_set_dmuxcr()`, `struct machine_data`, board hooks `p1022_ds_machine_probe()/remove()`, stream startup `p1022_ds_startup()`, and `p1022_ds_probe()`.
- Dependencies/integration: depends on `fsl_dma.h`, `fsl_ssi.h`, `fsl_utils.h`, WM8776 codec DAI names, and GUTS register access via `fsl,p1022-guts`.
- Risks/study notes: clock-frequency validation appears inconsistent: non-slave modes set directions but do not set `clk_frequency`, yet probe rejects zero frequency unconditionally. The card creates separate playback/capture links and relies on DT `fsl,playback-dma` / `fsl,capture-dma`.

## `sources/bpf-next/sound/soc/fsl/p1022_rdk.c`
- Purpose: machine driver for the P1022 RDK board, similar to `p1022_ds.c` but tailored to WM8960 and fixed I2S-slave assumptions.
- Important symbols: same GUTS helpers/pinmux flow, `p1022_rdk_startup()` using `snd_soc_dai_set_pll()`, and `p1022_rdk_probe()` fixed-format setup.
- Dependencies/integration: uses WM8960 codec DAI name `wm8960-hifi`, DMA channel helpers from `fsl_utils.h`, and `fsl,p1022-guts`.
- Risks/study notes: unlike the DS variant, this board ignores older `fsl,mode` and forces one configuration path. It shares similar manual GUTS ioremap/program/unmap logic and twin-link card construction.

## `sources/bpf-next/sound/soc/fsl/pcm030-audio-fabric.c`
- Purpose: simple fabric/machine driver for the Phytec pcm030 board, connecting MPC5200 PSC AC97 DAIs to a WM9712 codec device.
- Important symbols: static DAI link definitions `analog` and `iec958`, global `pcm030_card`, `pcm030_fabric_probe()`, and remove path unregistering both card and spawned codec platform device.
- Dependencies/integration: depends on board compatibility `phytec,pcm030`, AC97 CPU DAI names from `mpc5200_psc_ac97.c`, and a DT phandle `asoc-platform`.
- Risks/study notes: it dynamically allocates/registers a `wm9712-codec` platform device and requests the module explicitly; this is older-style glue compared with DT-native codec discovery.

## `sources/bpf-next/sound/soc/generic/Kconfig`
- Purpose: Kconfig menu for generic ASoC card/helpers under `sound/soc/generic`.
- Important symbols/configuration: `SND_SIMPLE_CARD_UTILS`, `SND_SIMPLE_CARD`, `SND_AUDIO_GRAPH_CARD`, `SND_AUDIO_GRAPH_CARD2`, `SND_AUDIO_GRAPH_CARD2_CUSTOM_SAMPLE`, and `SND_TEST_COMPONENT`.
- Dependencies/integration: `SND_SIMPLE_CARD` and graph-card options select `SND_SIMPLE_CARD_UTILS`; graph variants depend on `OF`.
- Risks/study notes: help text shows these drivers also cover DPCM/multi-CPU graph use cases; typos like “ststem” are cosmetic.

## `sources/bpf-next/sound/soc/generic/Makefile`
- Purpose: build wiring for generic ASoC card modules.
- Important symbols/configuration: object lists for `snd-soc-simple-card-utils`, `snd-soc-simple-card`, `snd-soc-audio-graph-card`, `snd-soc-audio-graph-card2`, custom sample, and test component, plus `obj-$(CONFIG_...)` hooks.
- Dependencies/integration: directly mirrors the Kconfig symbols and controls which objects become built modules/objects.
- Risks/study notes: straightforward; useful for mapping Kconfig options to actual compilation units.

## `sources/bpf-next/sound/soc/generic/audio-graph-card.c`
- Purpose: generic OF-graph-based ASoC machine/card parser that can build normal links or DPCM FE/BE topologies from graph endpoints.
- Important symbols: `graph_outdrv_event()` amplifier GPIO hook, `graph_parse_node()`, `graph_link_init()`, `graph_dai_link_of()` / `_dpcm()`, link-counting helpers, `audio_graph_parse_of()`, and `graph_probe()`.
- Dependencies/integration: heavily depends on `sound/graph_card.h` and “simple-card utils” helpers (`simple_util_*`, `graph_util_*`), DT graph endpoints/ports, optional `pa` GPIO, and `audio-graph-card` / `audio-graph-scu-card` compatibles.
- Risks/study notes: DPCM selection is heuristic unless `force_dpcm` is set: multiple codec endpoints or convert properties trigger FE/BE splitting. The parser reads properties from multiple hierarchy levels (`top`, `ports`, `port`, `endpoint`), so override precedence is important when studying DT behavior.
