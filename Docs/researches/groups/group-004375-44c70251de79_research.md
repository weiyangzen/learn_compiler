## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-i2s.c`
- Purpose: MT8365 ASoC DAI implementation for primary I2S and 2nd I2S, including clocking, format setup, DAPM widgets/routes, and a small ASRC path for slave-mode 2nd I2S capture.
- Important symbols: `struct mtk_afe_i2s_priv` holds per-port wiring/clocks/register offsets; `mt8365_i2s_priv[]` maps SoC-specific IDs; `get_iir_coef()` selects hard-coded ASRC IIR tables; `mt8365_dai_i2s_startup/prepare/shutdown()` manage clocks/register programming; `mt8365_afe_2nd_i2s_set_fmt()` stores BE format state in `be->fmt_mode`.
- Dependencies/integration: Uses `regmap`, ALSA SoC DAI ops, MT8365 helpers from `mt8365-afe-clk.h` / `mt8365-afe-common.h`, and register/bit definitions from the MT8365 register layer. It registers DAIs, DAPM widgets/routes, and private per-DAI state via `mt8365_dai_i2s_register()`.
- Risks/study notes: `mt8365_dai_set_config()` uses `config_val_in` in the output path, which looks asymmetric against `config_val_out`; verify intent. `get_iir_coef()` has explicit matrix markers for `IIR_RATIOVER` / `IIR_INV_COEF` but leaves those cases empty, so unsupported conversions silently disable IIR. `i2s_out_on_ref_cnt` underflow is clamped after decrement, but transient negatives indicate callers are not strictly paired.

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-pcm.c`
- Purpose: MT8365 PCM1 DAI driver for an external modem-style PCM interface, handling master/slave mode, inversion, frame format, and rate/width programming.
- Important symbols: `struct mt8365_pcm_intf_data` stores negotiated format state; `mt8365_dai_configure_pcm1()` writes `PCM_INTF_CON1`; `mt8365_dai_pcm1_set_fmt()` translates ALSA DAI format flags into driver-local state.
- Dependencies/integration: Relies on MT8365 common/clock helpers and register macros, registers a single `PCM1` DAI plus simple DAPM routes for playback/capture endpoints.
- Risks/study notes: Only `SND_SOC_DAIFMT_I2S` is accepted even though the block is named PCM; support is intentionally narrow. `prepare()` skips reconfiguration if both streams are already active, so shared playback/capture assumptions depend on `symmetric_rate` and `symmetric_sample_bits` being enforced correctly.

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-mt6357.c`
- Purpose: Machine driver wiring MT8365 audio frontends/backends to MT6357 codec and board-level pinctrl states.
- Important symbols: `mt8365_mt6357_priv` caches pinctrl states; `mt8365_mt6357_int_adda_startup/shutdown()` switch MOSI/MISO pin states; `mt8365_mt6357_dais[]` defines FE/BE DPCM links; `mt8365_mt6357_gpio_probe()` resolves/selects all named pin states.
- Dependencies/integration: Uses generic MediaTek soundcard helpers (`parse_dai_link_info`, `mtk_soundcard_common_probe`), ASoC DPCM link macros, and DT match data. Exposes card name `mt8365-evk`.
- Risks/study notes: `mt8365_mt6357_dev_probe()` ignores the return value of `mt8365_mt6357_gpio_probe()`, so pinctrl setup failures may be logged but not fail probe. `snd_soc_card_set_drvdata(card, soc_card_data)` means card drvdata is the wrapper, not `mach_priv`; later startup/shutdown dereference through helper accessors, so that contract matters.

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-reg.h`
- Purpose: Central MT8365 audio register map and bitfield definitions used by the MT8365 AFE/DAI drivers.
- Important symbols/configuration: Large address block for AFE/I2S/PCM/ASRC/DMIC/TDM/SPDIF registers; bit macros such as `AFE_I2S_CON_*`, `PCM_INTF_CON1_*`, `DMIC_TOP_CON_*`, `AFE_ASRC_2CH_*`; `MAX_REGISTER` caps regmap range.
- Dependencies/integration: Included by MT8365 driver code to keep MMIO access symbolic and shared across subdrivers.
- Risks/study notes: This file is ABI-critical for register programming; any bad offset/bit definition silently breaks hardware. A few macros encode values directly with `FIELD_PREP`, so callers must avoid double-prepping.

## `sources/bpf-next/sound/soc/meson/Kconfig`
- Purpose: Build-time configuration menu for Amlogic Meson ASoC drivers.
- Important symbols/configuration: Feature split between AIU, AXG FIFOs, TDM interface/formatters, SPDIF in/out, PDM, sound cards, codec glue, and internal DAC/HDMI helpers. `select` is used for hard deps, `imply` for softer optional stacks.
- Dependencies/integration: Governs which objects from `sound/soc/meson/Makefile` are built and which Linux subsystems are pulled in (`REGMAP_MMIO`, `COMMON_CLK_AXG_AUDIO`, `SND_PCM_IEC958`, etc.).
- Risks/study notes: `imply` rather than `select` means some runtime expectations depend on manual config enablement. Compile coverage is widened through `COMPILE_TEST && COMMON_CLK`.

## `sources/bpf-next/sound/soc/meson/Makefile`
- Purpose: Object aggregation and config-to-module mapping for Meson ASoC drivers.
- Important symbols/configuration: Composite module definitions like `snd-soc-meson-aiu-y := ...`; `obj-$(CONFIG_...)` bindings for each logical driver.
- Dependencies/integration: Mirrors Kconfig symbols exactly; AIU is assembled from FIFO, encoder, and codec-control units, while AXG family pieces are mostly one-object modules.
- Risks/study notes: Build composition shows intended layering: generic helpers (`meson-card-utils`, `meson-codec-glue`) are reused by multiple device drivers.

## `sources/bpf-next/sound/soc/meson/aiu-acodec-ctrl.c`
- Purpose: AIU internal DAC control component that muxes I2S/PCM input into the internal analog codec path.
- Important symbols: DAPM mux `ACODEC SRC`, output switch `ACODEC OUT EN`, three DAIs (`CTRL_I2S`, `CTRL_PCM`, `CTRL_OUT`), and `aiu_acodec_ctrl_input_hw_params()` which clamps output exposure to 2 channels.
- Dependencies/integration: Uses `meson-codec-glue` helpers for input/output glue behavior and DAI probe/remove logic; registered by `aiu.c` only on platforms with `has_acodec`.
- Risks/study notes: The custom enum put handler force-disconnects the mux before reprogramming clocks/data source, which is safer for DAPM state but easy to miss when tracing routing behavior. Probe sets a mandatory DIN skew workaround because otherwise output saturates.

## `sources/bpf-next/sound/soc/meson/aiu-codec-ctrl.c`
- Purpose: HDMI codec-control component that selects AIU PCM vs I2S input feeding the HDMI codec path.
- Important symbols: `aiu_codec_ctrl_mux_put_enum()` resets then reapplies both clock and data source; DAPM widget `HDMI CTRL SRC`; three DAIs mirroring the ACODEC structure.
- Dependencies/integration: Also built on `meson-codec-glue`; registered from `aiu.c` for all AIU variants.
- Risks/study notes: The mux logic hard-resets source selection before setting the new source, implying source switching is treated as disruptive and not glitch-free.

## `sources/bpf-next/sound/soc/meson/aiu-encoder-i2s.c`
- Purpose: Playback-side AIU I2S encoder programming, covering descriptor layout, clock divider selection, DAI format, and startup clock enable.
- Important symbols: `aiu_encoder_i2s_setup_desc()` programs 2ch/8ch and 16/32-bit descriptor modes; `aiu_encoder_i2s_set_clocks()` derives bclk/lrclk from MCLK; `set_more_div` handles newer divider hardware.
- Dependencies/integration: Uses `struct aiu` clock topology from `aiu.h`; exported DAI ops are consumed by the CPU DAI definitions in `aiu.c`.
- Risks/study notes: Only 2 or 8 channels are allowed via a runtime constraint. There is an explicit hardware quirk where 16-bit 8-channel mode needs a 50% larger divider; that is a key place to re-check if clocking bugs appear on older/newer SoCs.

## `sources/bpf-next/sound/soc/meson/aiu-encoder-spdif.c`
- Purpose: Playback-side AIU SPDIF encoder programming for sample width, IEC958 channel status words, divider control, and trigger-time hold release.
- Important symbols: `aiu_encoder_spdif_setup_cs_word()` writes consumer channel status words; `aiu_encoder_spdif_hw_params()` sets SPDIF framing mode and MCLK; `aiu_encoder_spdif_hold()` gates output around trigger transitions.
- Dependencies/integration: Uses ALSA IEC958 helpers and `struct aiu` clocks; paired with the SPDIF FIFO and exported through `aiu.c`.
- Risks/study notes: Physical width support is only 16 or 32 bits here. Startup explicitly reparents the SPDIF MCLK mux to a dedicated parent, documenting an assumption that PLL choice remains synchronous enough when sharing data origins.

## `sources/bpf-next/sound/soc/meson/aiu-fifo-i2s.c`
- Purpose: I2S playback FIFO specialization on top of the generic AIU FIFO helper.
- Important symbols: `fifo_i2s_pcm` runtime capabilities, `aiu_fifo_i2s_trigger()` with I2S reset pulse on start-like commands, `aiu_fifo_i2s_hw_params()` programming sample width and IRQ periodicity.
- Dependencies/integration: Wraps generic helpers from `aiu-fifo.c`; bound into `aiu.c` as the `I2S FIFO` CPU DAI.
- Risks/study notes: The code manually asserts `AIU_I2S_MISC_FORCE_LEFT_RIGHT` following vendor behavior even though many SoCs already default it, so format bugs may cluster here if vendor assumptions differ across revisions.

## `sources/bpf-next/sound/soc/meson/aiu-fifo-spdif.c`
- Purpose: SPDIF playback FIFO specialization on top of the generic AIU FIFO helper.
- Important symbols: DCU enable/disable in `fifo_spdif_dcu_enable()`, trigger hook that mirrors FIFO trigger state into the DCU, and `fifo_spdif_hw_params()` which sets linear PCM mode plus period-byte IRQ pacing.
- Dependencies/integration: Uses generic AIU FIFO infra and feeds the SPDIF encoder path registered in `aiu.c`.
- Risks/study notes: `fifo->fifo_block` is set to `1` in probe despite `fifo_spdif_pcm.period_bytes_min` being 8; that is likely intentional because the generic FIFO address arithmetic uses burst bytes, but it is worth tracking when debugging alignment/IRQ cadence.

## `sources/bpf-next/sound/soc/meson/aiu-fifo.c`
- Purpose: Generic AIU playback FIFO support: DMA window programming, pointer reporting, trigger enable, IRQ handling, and managed DMA buffer allocation.
- Important symbols: `struct aiu_fifo` usage via per-DAI DMA data; `aiu_fifo_hw_params()` writes start/read/end and mask registers; `aiu_fifo_isr()` only signals `snd_pcm_period_elapsed()`.
- Dependencies/integration: Backing helper for both I2S and SPDIF FIFO drivers; depends on `snd_soc_component_*` register access and basic clock/IRQ APIs.
- Risks/study notes: Pointer calculation assumes the hardware read pointer stays within the programmed ring window and monotonically advances modulo ALSA buffer. IRQs are requested per substream, so repeated open/close pairing must stay strict.

## `sources/bpf-next/sound/soc/meson/aiu-fifo.h`
- Purpose: Public helper API and state container for AIU FIFO users.
- Important symbols/configuration: `struct aiu_fifo` fields (`pcm`, `mem_offset`, `fifo_block`, `pclk`, `irq`) and the helper entry points used by I2S/SPDIF specializations.
- Dependencies/integration: Shared only inside the Meson AIU driver family.
- Risks/study notes: Small header, but `fifo_block` semantics are central because both constraints and DMA end-pointer programming depend on it.

## `sources/bpf-next/sound/soc/meson/aiu.c`
- Purpose: Core Meson AIU platform driver registering CPU DAIs plus HDMI/internal-DAC codec-control components, and owning clocks/IRQs/regmap.
- Important symbols: `aiu_cpu_dai_drv[]` exposes FIFO and encoder DAIs; DAPM mux `SPDIF SRC SEL` chooses SPDIF FIFO vs I2S FIFO as encoder source; `aiu_of_xlate_dai_name()` resolves phandle arguments; platform data flags distinguish GXBB/GXL/Meson8 capabilities.
- Dependencies/integration: Central composition point for `aiu-fifo-*`, `aiu-encoder-*`, `aiu-codec-ctrl`, and `aiu-acodec-ctrl`. Uses `devm_regmap_init_mmio`, bulk clocks, named IRQs, and SoC match data.
- Risks/study notes: Error unwind uses `snd_soc_unregister_component(dev)` after partial registration; because multiple components are registered on the same device, review removal ordering if probe changes later. `aiu_cpu_component_probe()` enables I2S `PCLK` solely so a DAPM control can read/write registers.

## `sources/bpf-next/sound/soc/meson/aiu.h`
- Purpose: Shared AIU data structures, register offsets, formats, and exported registration/probe helpers.
- Important symbols/configuration: `struct aiu`, `struct aiu_interface`, platform flags `has_acodec` and `has_clk_ctrl_more_i2s_div`, register offsets like `AIU_CLK_CTRL`, `AIU_MEM_I2S_START`, `AIU_HDMI_CLK_DATA_CTRL`, and `AIU_FORMATS`.
- Dependencies/integration: Included by all AIU subdrivers.
- Risks/study notes: `AIU_FORMATS` only advertises `S16_LE/S20_LE/S24_LE`, while some internal control components expose broader logical formats; that separation matters when tracing end-to-end constraints.

## `sources/bpf-next/sound/soc/meson/axg-card.c`
- Purpose: AXG/G12A sound-card machine driver that parses DT-defined FE/BE links, especially TDM links with slot masks and optional loopback backends.
- Important symbols: `struct axg_dai_link_tdm_data` carries per-link TDM config; `axg_card_parse_tdm()` populates masks/slot widths and appends loopback links; `axg_card_tdm_dai_init()` programs codec and CPU slot maps.
- Dependencies/integration: Built on generic `meson-card` helpers plus TDM interface helper `axg_tdm_set_tdm_slots()`. Match data hooks into `meson_card_probe`.
- Risks/study notes: Link array is reallocated dynamically to inject loopback links, so index management is delicate. Slot parsing disables playback/capture directions when masks are empty; malformed DT can silently reshape link capabilities before later failure.

## `sources/bpf-next/sound/soc/meson/axg-fifo.c`
- Purpose: Common AXG/G12A FIFO platform logic shared by playback (`frddr`) and capture (`toddr`) style frontends.
- Important symbols: `axg_fifo_pcm_open/close/hw_params/trigger/pointer`, generic threaded IRQ handler, `struct axg_fifo_match_data` with threshold field description, and `axg_fifo_probe()` creating regmap/clock/reset/IRQ state.
- Dependencies/integration: Lower layer under `axg-frddr.c` and likely `axg-toddr.c`; uses regmap-field for SoC-specific threshold bits.
- Risks/study notes: FIFO threshold is chosen as `min(period/2, fifo->depth/2)`, which is latency-oriented but may behave differently with very small periods. Missing `amlogic,fifo-depth` falls back to 256 bytes with a warning, so old DTs may work but suboptimally.

## `sources/bpf-next/sound/soc/meson/axg-fifo.h`
- Purpose: Shared AXG FIFO register definitions, formats, state structure, and exported helper prototypes.
- Important symbols/configuration: `AXG_FIFO_FORMATS`, `AXG_FIFO_BURST`, FIFO register offsets and interrupt bits, `struct axg_fifo`, `struct axg_fifo_match_data`.
- Dependencies/integration: Included by FE drivers like `axg-frddr.c`; paired tightly with `axg-fifo.c`.
- Risks/study notes: Register field naming is the contract between generic FIFO code and per-SoC match data; wrong `REG_FIELD` selection in a consumer would misprogram thresholds without compiler help.

## `sources/bpf-next/sound/soc/meson/axg-frddr.c`
- Purpose: Playback frontend FIFO driver for AXG/G12A/SM1, adding output-routing DAPM controls on top of generic AXG FIFO DMA support.
- Important symbols: `axg_frddr_dai_hw_params()` trims effective FIFO depth for latency; `g12a_frddr_dai_prepare()` resets read pointer using `FIFO_INIT_ADDR`; multiple DAPM topologies model AXG single-sink vs G12A/SM1 multi-source routing.
- Dependencies/integration: Uses `axg_fifo_probe()` with SoC-specific `axg_fifo_match_data`; register layout differences are encoded in DAPM controls and component definitions.
- Risks/study notes: G12A/SM1 expose three independently enabled output selections; routing bugs may stem from CTRL0 vs CTRL2 differences. Legacy naming is enabled, so userspace-visible DAI names stay stable.

## `sources/bpf-next/sound/soc/meson/axg-pdm.c`
- Purpose: AXG PDM capture DAI with programmable HCIC/LPF/HPF filter chain, dclk/sysclk management, and sample-pointer timing setup.
- Important symbols: `struct axg_pdm_filters` and baked-in default taps/config; `axg_pdm_set_lpf_filters()` streams coefficients into coefficient RAM; `axg_pdm_hw_params()` derives oversampling, clocks, and enabled channels.
- Dependencies/integration: Standalone regmap-based capture component; depends on three clocks (`pclk`, `dclk`, `sysclk`) and uses DT match data for platform filter config.
- Risks/study notes: Filter coefficients are hard-coded “sane defaults”; the comment explicitly says firmware/configurable alternatives may be needed later. Sample-pointer math depends on `sysclk` not exceeding a limit relative to `dclk`; overflow is guarded but only after clocks are programmed.

## `sources/bpf-next/sound/soc/meson/axg-spdifin.c`
- Purpose: AXG SPDIF input capture driver with mode/rate-detection programming and ALSA controls for lock rate and IEC958 status bytes.
- Important symbols: `axg_spdifin_sample_mode_config()` computes timer/threshold tables from reference clock and mode-rate table; `axg_spdifin_get_rate()` derives current lock rate from status bits; custom kcontrols expose capture switch, source A/B, mask, and status.
- Dependencies/integration: Standalone regmap component, using `pclk` and `refclk`, with rates generated from `mode_rates` in SoC config.
- Risks/study notes: The large comment documents unreliable mode-change IRQ behavior and unstable no-signal detection; this driver intentionally does not try to enforce requested sample rate against detected lock. Any future auto-stop/autonotify work must solve that reliability gap first.

## `sources/bpf-next/sound/soc/meson/axg-spdifout.c`
- Purpose: AXG SPDIF output DAI and component with playback controls, channel-status programming, mute, and DAPM input muxing.
- Important symbols: `axg_spdifout_sample_fmt()` programs channel mask and FIFO sample packing; `axg_spdifout_set_chsts()` writes IEC958 channel-status registers; `axg_spdifout_set_bias_level()` enables `mclk` only in `PREPARE`.
- Dependencies/integration: Standalone regmap component with `pclk` and `mclk`; ALSA controls expose gain, switch, gain-enable, and channel-mix.
- Risks/study notes: Comment notes the documented meaning of `*_SEL` bits is inverted in practice; this is a strong hardware-quirk warning. Supported PCM formats top out at `S24_LE` here even though other blocks advertise more.

## `sources/bpf-next/sound/soc/meson/axg-tdm-formatter.c`
- Purpose: Shared formatter framework for TDM input/output formatter blocks, managing attachment to `axg_tdm_stream`, power-up clock parenting, reset, and enable/disable sequencing.
- Important symbols: `axg_tdm_formatter_set_channel_masks()` distributes active channels across lane slot masks; `axg_tdm_formatter_event()` hooks DAPM power events; `axg_tdm_stream_start/stop/set_cont_clocks()` coordinate all attached formatters per stream.
- Dependencies/integration: Core glue under `axg-tdmin`/`axg-tdmout`; depends on `axg-tdm.h` stream/iface abstractions and a per-device formatter driver descriptor.
- Risks/study notes: The channel-distribution algorithm intentionally mimics hardware lane packing; it is non-obvious and central to channel ordering. Formatter enable path resets hardware on every start to avoid a documented g12a lane-start bug.

## `sources/bpf-next/sound/soc/meson/axg-tdm-formatter.h`
- Purpose: Public interface for TDM formatter drivers.
- Important symbols/configuration: `struct axg_tdm_formatter_hw`, `struct axg_tdm_formatter_ops`, `struct axg_tdm_formatter_driver`, and exported helpers for mask programming, DAPM event handling, and platform probe.
- Dependencies/integration: Shared by TDM formatter implementations such as `axg-tdmin.c`.
- Risks/study notes: Small but important abstraction boundary: formatter implementations only provide stream discovery plus enable/disable/prepare hooks.

## `sources/bpf-next/sound/soc/meson/axg-tdm-interface.c`
- Purpose: Generic TDM backend interface driver that owns pad/loopback DAIs, slot-mask validation, sysclk/format handling, clock generation, and stream lifecycle.
- Important symbols: `axg_tdm_set_tdm_slots()` rewrites DAI stream channel/format capabilities based on masks and slot width; `axg_tdm_iface_set_sclk/lrclk()` derive and phase-align clocks; `axg_tdm_iface_trigger()` starts/stops attached formatter streams.
- Dependencies/integration: Consumed by machine drivers like `axg-card.c`; depends on `axg_tdm_stream` helpers from `axg-tdm.h` and ALSA DAI clock/format APIs.
- Risks/study notes: Format support is split by frame style and clock-master mode; only `BP_FP` and `BC_FC` are accepted. `iface->rate` is stored for component-wide symmetry, so simultaneous streams rely on correct ordering of startup/hw_params across DAIs.

## `sources/bpf-next/sound/soc/meson/axg-tdm.h`
- Purpose: Shared TDM interface/stream state and helper declarations.
- Important symbols/configuration: `struct axg_tdm_iface`, `struct axg_tdm_stream`, `AXG_TDM_NUM_LANES`, `AXG_TDM_CHANNEL_MAX`, inline helpers `axg_tdm_lrclk_invert()` and `axg_tdm_sclk_invert()`.
- Dependencies/integration: Included across TDM interface and formatter drivers.
- Risks/study notes: `mask` pointers are owned externally and reused by stream logic; lifetime must match the DAI lifetime. Clock inversion helpers encode the driver’s interpretation of ALSA DAI format flags and are reused widely.

## `sources/bpf-next/sound/soc/meson/axg-tdmin.c`
- Purpose: AXG/G12A/SM1 TDM input formatter driver built on the shared formatter framework.
- Important symbols: `axg_tdmin_prepare()` maps DAI format into skew/I2S-mode/ws-invert/slot-width bits and programs per-lane masks; DAPM graph exposes 16 selectable input lanes through `SRC SEL`, then `DEC`, then `OUT`.
- Dependencies/integration: Provides an `axg_tdm_formatter_driver` to `axg_tdm_formatter_probe()`, and discovers the active backend `axg_tdm_stream` by walking source DAPM paths.
- Risks/study notes: Stream discovery is recursive over DAPM source paths; routing mistakes can yield `NULL` streams only at power-up time. Format handling explicitly supports I2S, DSP_A/B, and left-justified cases via skew rules; unsupported formats fail in `prepare()`.
