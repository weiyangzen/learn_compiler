## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-clk.c`
- Purpose: MT8188 AFE clock-control implementation. It maps logical clock IDs to clock names, initializes per-PLL tuner state, exposes basic clk helpers, and sequences the main audio/A1SYS/A2SYS/APLL enable paths used by DAIs and runtime PM.
- Important symbols: `aud_clks[]` is the lookup table consumed by `devm_clk_get`; `mt8188_afe_tuner_cfgs[]` describes register/bit defaults for five APLL tuner blocks; `mt8188_afe_enable_apll_tuner()` and `mt8188_afe_disable_apll_tuner()` maintain a spinlock-protected `ref_cnt`; `mt8188_apll1_enable()`/`mt8188_apll2_enable()` perform the actual APLL domain bring-up.
- Dependencies: Linux common clock API (`clk_prepare_enable`, `clk_set_rate`, `clk_set_parent`), `regmap_update_bits`, and MT8188 register/enum definitions from `mt8188-afe-common.h`, `mt8188-reg.h`, and `mt8188-audsys-clk.h`.
- Integration role: Called from probe (`mt8188_afe_init_clock()`), runtime suspend/resume (`*_enable_reg_rw_clk`, `*_enable_main_clock`), and DAI paths such as ETDM/APLL routing. It also exports generic helpers with `EXPORT_SYMBOL_GPL`.
- Risks: `MT8188_CLK_AUD_TOP0_SPDF` exists in the enum but has no initializer in `aud_clks[]`; because `mt8188_afe_init_clock()` iterates all `MT8188_CLK_NUM` entries, that sparse hole can lead to an unexpected `devm_clk_get()` call with a null name. Tuner register descriptions exist for PLL3-PLL5, but `mt8188_afe_enable_tuner_clk()`/`disable_tuner_clk()` only support PLL1/PLL2, so those other configs are not actually usable here. Several bulk enable helpers ignore per-clock return values.
- Study notes: The rate-selection policy is simple: `rate % 8000 == 0` chooses APLL1, otherwise APLL2. Top clock-gating helpers are register-mask wrappers for `ASYS_TOP_CON`, while AFE power itself is a single bit in `AFE_DAC_CON0`.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-clk.h`
- Purpose: public clock-control header for the MT8188 AFE driver family.
- Important symbols: `APLL1_W_NAME`/`APLL2_W_NAME` provide canonical DAPM widget names; the `MT8188_CLK_*` enum defines the shared clock index space used by `afe_priv->clk`; `MT8188_AUD_PLL*` and `MT8188_MCK_SEL_*` encode APLL and master-clock source selections.
- Dependencies: forward-declares `struct mtk_base_afe`; relies on Linux `struct clk` types in function prototypes.
- Integration role: included by the platform file and DAI implementations so they can share the same clock IDs and helper APIs.
- Risks: the enum ordering is ABI-like within this driver subset because array indexing in `.c` files depends on exact positional alignment. Any insertion or omission must be mirrored in `aud_clks[]` and related tables.
- Study notes: The API surface is intentionally narrow: source/rate queries, clock init, raw clk wrappers, APLL enable/disable, and main/regmap-access clock sequencing.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-common.h`
- Purpose: shared MT8188 AFE driver definitions spanning DAI IDs, IRQ IDs, top-clock-gate IDs, per-device private state, and helper declarations.
- Important symbols: the first enum lays out the driver-local DAI/memif/IO index space; `MT8188_TOP_CG_*` is used by the clock code; `MT8188_AFE_IRQ_*` indexes `afe->irqs`; `struct mt8188_afe_private` stores clock arrays, regmap handles, IRQ timing state, MTKAIF calibration state, and one `dai_priv[]` slot per DAI.
- Dependencies: ALSA SoC core, regmap, linked-list support, and the shared MediaTek AFE base layer (`../common/mtk-base-afe.h`).
- Integration role: this is the central glue header for the whole MT8188 audio driver subset; nearly every `.c` file relies on its enums and `afe_priv` layout.
- Risks: `dai_priv[]` is a typeless `void *` registry shared across unrelated DAIs, so correctness depends entirely on each caller using the right index and cast.
- Study notes: `MT8188_SOC_ENUM_EXT` wraps `snd_kcontrol_new` construction and is used heavily in the PCM/memif control definitions.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-pcm.c`
- Purpose: top-level ALSA SoC platform driver for the MT8188 AFE. It defines memif/IRQ/register metadata, DAPM graph pieces for memory interfaces, runtime PM behavior, IRQ handling, regmap setup, device-tree parsing, and probe-time assembly of sub-DAIs.
- Important symbols: `mt8188_afe_rates[]` and `mt8188_afe_fs_timing()` translate sample rates to hardware FS codes; `memif_data[]` and `irq_data[]` are the key hardware description tables; `mt8188_afe_irq_handler()` dispatches `snd_pcm_period_elapsed`; `mt8188_afe_runtime_suspend()`/`resume()` manage regcache and clock state; `mt8188_afe_pcm_dev_probe()` wires everything together.
- Dependencies: ALSA PCM/SoC APIs, regmap, runtime PM, reset controller, reserved-memory/DMA setup, ARM SMC (`arm_smccc_smc`), syscon lookup, and MediaTek common AFE helpers such as `mtk_afe_combine_sub_dai`, `mtk_memif_set_enable`, and FE ops.
- Integration role: this is the entry point bound to `compatible = "mediatek,mt8188-afe"`. It allocates `struct mtk_base_afe`, initializes clocks before regmap, registers all DAI blocks via callback list, and registers the final ALSA component.
- Risks: large hard-coded routing/control tables are easy to desynchronize from register definitions. Many `regmap_update_bits()` and helper calls are not checked in noncritical paths. The interrupt handler relies on static `memif->irq_usage` mappings and manual clear-bit tables; any mismatch here breaks period interrupts. Runtime-PM bypass during initial regmap capture is subtle and easy to regress.
- Study notes: the memif FE trigger path programs memif enable, IRQ counter, IRQ FS, optional capture delay, then IRQ enable. `mt8188_afe_memif_const_irqs[]` shows the fixed memif-to-IRQ topology. `mt8188_is_volatile_reg()` is large because regcache must avoid stale reads from many monitor/current registers.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-audsys-clk.c`
- Purpose: registers audsys-local gate clocks backed directly by AFE MMIO, then publishes them through `clkdev` so later `devm_clk_get()` calls can resolve names like `"aud_afe"` or `"aud_memif_ul1"`.
- Important symbols: `struct afe_gate` describes one gate register/bit/parent tuple; `aud_clks[]` enumerates all registered gates across `AUDIO_TOP_CON0/1/3/4/5/6`; `mt8188_audsys_clk_register()` is the public entry point; `mt8188_audsys_clk_unregister()` tears them down through a devm action.
- Dependencies: Linux clock provider core (`clk_register_gate`, `clk_unregister_gate`, `clkdev_add`, `clkdev_drop`) plus MT8188 register IDs and audsys clock IDs.
- Integration role: invoked early by `mt8188_afe_init_clock()` so the main clock-init path can immediately resolve these locally registered gates by name.
- Risks: failed `clk_register_gate()` calls are logged and skipped rather than failing probe, so later code may discover missing clocks only indirectly. The ID/order contract between `aud_clks[]` and `CLK_AUD_*` is fully manual.
- Study notes: parent names here must match the parent clock names exposed elsewhere in the tree; this file only creates leaf gate clocks, not PLLs or top muxes/dividers.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-audsys-clk.h`
- Purpose: minimal public declaration for audsys gate registration.
- Important symbols: `mt8188_audsys_clk_register(struct mtk_base_afe *afe)`.
- Dependencies: relies on the caller already knowing `struct mtk_base_afe` from common headers.
- Integration role: included by the AFE clock implementation so probe-time clock setup can bootstrap local gate clocks.
- Risks: none in the header itself beyond its dependence on external type visibility.
- Study notes: this header intentionally exposes only registration, not clock IDs; those live in `mt8188-audsys-clkid.h`.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-audsys-clkid.h`
- Purpose: defines the audsys gate-clock ID namespace used to index `aud_clks[]` in `mt8188-audsys-clk.c`.
- Important symbols: `CLK_AUD_*` values for AFE core, tuners, DMICs, memifs, ASRCs, and system domains; `CLK_AUD_NR_CLK` is the array bound.
- Dependencies: none beyond normal C enum use.
- Integration role: keeps the gate-registration table and lookup storage (`afe_priv->lookup`) on a shared index scheme.
- Risks: ordering must remain identical to the `aud_clks[]` table; there is no name-based safety net once code indexes by enum.
- Study notes: this ID space is distinct from `MT8188_CLK_*` in `mt8188-afe-clk.h`; the former describes locally registered audsys gates, the latter describes all clocks the driver expects to fetch and use.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-adda.c`
- Purpose: implements the ADDA playback/capture DAI block, including MTKAIF receive calibration handling, ADDA DAPM graph, gain path selection, microphone-type switching, and per-stream sample-rate setup.
- Important symbols: `mt8188_adda_mtkaif_init()` programs protocol and per-channel delay based on cached MTKAIF calibration results; `mtk_dai_adda_priv` tracks whether hi-res clocks are required; `mtk_dai_da_configure()` and `mtk_dai_ad_configure()` write the core ADDA rate/mode registers; `mtk_dai_adda_hw_params()` flips the hi-res requirement based on `rate > 48000`.
- Dependencies: regmap, ALSA DAPM/DAI APIs, shared MTK ADDA helpers from `../common/mtk-dai-adda-common.h`, and the shared MTKAIF state in `afe_priv->mtkaif_params`.
- Integration role: registered via `mt8188_dai_adda_register()` into the sub-DAI list; exposes `"DL_SRC"` and `"UL_SRC"` DAIs and contributes DAPM widgets/routes/controls consumed by the final component.
- Risks: name-based lookup in `get_adda_priv_by_name()` uses `strstr()` on widget names, so a naming change can silently break hi-res clock gating. DMIC selection for ADDA capture comes from a single global `mtkaif_dmic_on` flag, not from per-stream configuration.
- Study notes: DAPM supplies sequence ADDA power-up carefully: AFE enable, playback/capture enable, MTKAIF config, then clock supplies. Post-powerdown paths intentionally sleep about 125 us to cover one 8 kHz frame period.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-dmic.c`
- Purpose: implements the digital microphone capture DAI, including DMIC array routing, IIR coefficient programming, optional per-DMIC hardware gain, hi-res clock gating, and DAPM-controlled start/stop sequencing.
- Important symbols: `struct mtk_dai_dmic_priv` caches gain-enable bits, requested channel count, and hi-res requirement; `mtk_dai_dmic_iir_coeff_reg_defaults[]` is the built-in filter table; `mtk_dai_dmic_hw_params()` derives rate mode, configures all active DMIC blocks, and stores channel count; `mtk_dmic_event()` handles FIFO reset, source enable, clock enable, and teardown.
- Dependencies: regmap, ALSA SoC/DAPM, shared clock helpers, and numerous DMIC register bit macros from `mt8188-reg.h`.
- Integration role: registered as the `"DMIC"` capture DAI; routes captured data into mixers `I004`-`I011`, which then feed memif capture paths defined elsewhere.
- Risks: power-event handlers assume `dmic_priv->channels` has already been populated by `hw_params`; otherwise they return `-EINVAL`. Hardware-gain controls are keyed by hard-coded control-name string comparisons. Hi-res mode enables all four `aud_dmic_hires*` gates whenever the stream rate is 96 kHz.
- Study notes: channel count maps to DMIC block count in coarse 2-channel steps (`1->DMIC0`, `2->DMIC1`, `3->DMIC2`, `4+->DMIC3`), and the event code iterates downward from that computed highest active block.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-etdm.c`
- Purpose: implements ETDM input/output and DisplayPort/HDMI-style output DAIs. It covers format/inversion/slave-mode setup, mclk/APLL selection, cowork sync mode between ETDM blocks, HDMI channel muxing, DAPM graphs, and per-port clock-source controls.
- Important symbols: `struct mtk_dai_etdm_priv` is the core per-port state cache; `get_etdm_reg()` maps DAI IDs to register banks; `mtk_dai_etdm_enable_mclk()` programs top mux/div clocks and optional output direction; `mtk_dai_etdm_configure()` plus `_in_configure()`/`_out_configure()` emit hardware register settings; `mt8188_dai_etdm_parse_of()` reads DT properties for multi-pin mode, cowork source, and disabled input channels.
- Dependencies: ALSA DAI/DAPM, regmap, clock helpers from `mt8188-afe-clk.c`, device-tree properties, and shared sample-rate helpers like `mt8188_afe_fs_timing()`.
- Integration role: contributes DAIs for `ETDM1_IN`, `ETDM2_IN`, `ETDM1_OUT`, `ETDM2_OUT`, `ETDM3_OUT`, and `DPTX`; also provides the DAPM link between DL10 and HDMI/DPTX channel muxes, and between ETDM capture pins and UL memifs.
- Risks: `afe_priv->dai_priv[MT8188_AFE_IO_DPTX]` is aliased to the same private object as `ETDM3_OUT`, so state changes on one affect the other by design. `get_etdm_id_by_name("DPTX")` resolves to `ETDM3_OUT`, which is subtle but important when reading DAPM callbacks. `mtk_dai_etdm_enable_mclk()` ignores the result of `mt8188_afe_set_clk_rate()` and always returns success after enabling the divider clock. Cowork-source validation only catches some bad topologies.
- Study notes: APLL choice is rate-based unless a fixed APLL is preselected. Input ports can disable individual stereo pairs using DT-provided channel masks. DPTX/ETDM3 share the same physical register bank but have different DAI identities and some dedicated event handling.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-pcm.c`
- Purpose: implements the PCM interface DAI, with playback/capture DAPM routes, format/master/slave configuration, and rate-dependent register programming.
- Important symbols: `struct mtk_dai_pcmif_priv` stores cached format/inversion/master-slave settings from `set_fmt`; `mtk_dai_pcm_mode()` maps a small set of rates to hardware mode values; `mtk_dai_pcm_configure()` writes `PCM_INTF_CON1/2`; `mtk_dai_pcm_prepare()` lazily programs the block when neither direction is already active.
- Dependencies: ALSA SoC DAI/DAPM APIs, regmap, shared rate helper `mt8188_afe_fs_timing()`, and audsys clock supplies `aud_asrc11`, `aud_asrc12`, `aud_pcmif`.
- Integration role: registered as `"PCM1"` with symmetric playback/capture capabilities and linked into the overall routing graph via mixers `O000`/`O001` and capture endpoints `I002`/`I003`.
- Risks: `mtk_dai_pcm_configure()` uses `dai->symmetric_sample_bits` as `bit_width`; in this driver that field is configured as the boolean constraint flag `1`, not the runtime sample width, so the PCM bit-width/word-length programming looks suspect. Slave mode includes a `TODO` for ASRC handling, so that path is incomplete in the visible code.
- Study notes: clock-domain selection distinguishes 8 kHz-family and 44.1 kHz-family rates via `runtime->rate % 8000`. DSP A/B formats force a short sync length of 1; I2S-style formats use the sample-bit width.
