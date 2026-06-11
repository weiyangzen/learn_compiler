## `sources/bpf-next/sound/soc/mediatek/mt8192/Makefile`
- Builds the MT8192 ASoC audio platform driver as `snd-soc-mt8192-afe.o` from the core AFE, clock, GPIO, control, and DAI implementation units.
- `CONFIG_SND_SOC_MT8192` gates the main SoC audio block; `CONFIG_SND_SOC_MT8192_MT6359_RT1015_RT5682` adds a specific machine driver object for a codec/amplifier combination.
- Integration role is purely Kbuild composition: this file defines which source files form the platform driver boundary for this subset.
- Study note: the object list shows the internal layering clearly: `afe-pcm` is the platform root, `afe-clk/gpio/control` are shared helpers, and `dai-*` files register functional endpoints.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-clk.c`
- Purpose is MT8192 audio clock orchestration: bootstraps clock handles, enables/disables top-level AFE clocks, configures APLL1/APLL2 paths, and manages per-port master clocks through `mt8192_mck_enable()`/`mt8192_mck_disable()`.
- Important symbols: `aud_clks[]` maps local clock IDs to DT/CCF names; `apll1_mux_setting()` and `apll2_mux_setting()` switch mux parents; `mt8192_get_apll_by_rate()` uses `rate % 8000` to choose 48k-family vs 44.1k-family PLLs; `mck_div[]` binds each MCK/BCK logical ID to mux/divider clocks.
- Dependencies are Linux CCF (`clk_prepare_enable`, `clk_set_parent`, `clk_set_rate`), regmap writes to APLL tuner and HD engine registers, and `mt8192_afe_private` from `mt8192-afe-common.h`.
- Integration role: every DAI that needs MCLK/BCLK/APLL routing depends on this file; runtime PM in `mt8192-afe-pcm.c` uses `mt8192_afe_enable_clock()` and `mt8192_afe_disable_clock()`, while I2S/TDM use the MCK helpers.
- Risks: error paths do not unwind already-enabled clocks, so partial failures can leak enable counts; `mt8192_init_clock()` tolerates missing clocks by storing `NULL`, but later paths dereference `afe_priv->clk[...]` without null checks; APLL enable helpers ignore the return value from `apll*_mux_setting()`.
- Study note: the `mck_div` struct still carries deprecated raw register fields that are unused here, showing an ongoing transition toward full CCF-based divider control.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-clk.h`
- Header defines the MT8192 audio clock/register ABI for this driver subset: raw register offsets, bitfield macros, clock ID enum, APLL names, and exported clock helper prototypes.
- Important configuration: `CLK_*` enum indices must stay aligned with `aud_clks[]` in `mt8192-afe-clk.c`; `APLL1_W_NAME`/`APLL2_W_NAME` are string keys used in DAPM conditional routing.
- Dependencies: consumed by the clock implementation and by DAI files that need clock IDs or helper APIs.
- Integration role: this is the shared contract between the clock backend and DAI/platform code.
- Risks: visible macro inconsistencies exist in `CLK_AUDDIV_4` masks, where `APLL12_CK_DIV8_MASK_SFT` and `APLL12_CK_DIV9_MASK_SFT` are both defined as `(0xff << 0)` despite shifts 8 and 16; if used directly, those macros would target the wrong bitfields.
- Study note: many low-level divider macros are marked as effectively legacy by the comment near `mt8192_mck_enable()` in the header.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-common.h`
- Central shared definition header for the MT8192 AFE driver: enumerates MEMIFs, DAIs, IRQ IDs, MCK IDs, MTKAIF protocol variants, and the private per-device state struct.
- Important symbols: `struct mt8192_afe_private` carries clock/regmap handles, per-DAI `dai_on[]` and `dai_priv[]`, MTKAIF calibration/config state, and cached MCK rates.
- Dependencies: pulls in Mediatek AFE base types and `mt8192-reg.h`; all implementation files in this subset depend on it.
- Integration role: this is the cross-file state schema. The platform probe allocates it, clock/GPIO code populates infrastructure members, and each DAI file stores its own private config through `dai_priv[]`.
- Risks: `dai_priv[]` is an untyped `void *` registry keyed by DAI IDs, so correctness depends on every caller using the right ID and struct type.
- Study note: the enum layout intentionally places DAI IDs after MEMIF IDs, which lets the same rate-transform and routing code switch on a single integer namespace.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-control.c`
- Implements shared helper logic rather than user-facing controls: rate-to-register encoding and generic per-DAI private-data allocation.
- Important symbols: `mt8192_general_rate_transform()`, `dai_memif_rate_transform()`, `pcm_rate_transform()`, and dispatcher `mt8192_rate_transform()`; `mt8192_dai_set_priv()` allocates/copies DAI-private structs into `afe_priv->dai_priv[id]`.
- Dependencies: device logging, devm allocation, and `mt8192_afe_private`.
- Integration role: all MEMIF/DAI hw_params paths use these rate encoders; I2S and other DAI registration code use `mt8192_dai_set_priv()` for per-endpoint state.
- Risks: unsupported rates silently fall back to default register values after a warning, which is safer than failing but can mask configuration bugs.
- Study note: only `MEMIF_DAI`, `MEMIF_MOD_DAI`, and `DAI_PCM_*` have special rate domains; everything else uses the general table.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-gpio.c`
- Provides pinctrl-based pad mux switching for audio pins: ADDA data lanes, multiple I2S ports, VOW, TDM, and clock/data variants.
- Important symbols: global `aud_gpios[]` maps logical audio GPIO states to DT pinctrl state names; `mt8192_afe_gpio_init()` resolves them; `mt8192_afe_gpio_request()` is the public DAI-oriented switchboard.
- Dependencies: Linux pinctrl consumer API, `mt8192-afe-common.h` DAI IDs, and the exported header.
- Integration role: DAPM event handlers in ADDA/I2S/TDM call `mt8192_afe_gpio_request()` to assert or deassert pinmux state as streams power up or down.
- Risks: `aud_pinctrl` and `aud_gpios` are global statics, so the code assumes a single device instance; most request paths ignore `mt8192_afe_gpio_select()` return values and still return success; initialization quietly leaves unresolved states unprepared.
- Study note: `mt8192_afe_gpio_init()` forces `CLK_MOSI` on and explicitly initializes ADDA GPIOs to the disabled state.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-gpio.h`
- Small interface header exposing GPIO init and per-DAI request APIs.
- Dependencies are intentionally minimal: only forward-declares `struct device`.
- Integration role: used by platform and DAI code to avoid direct knowledge of the internal pinctrl tables.
- Study note: the API shape shows GPIO control is keyed by `dai` plus `uplink`, not by pin name, which keeps DAPM event code simple.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-pcm.c`
- This is the platform-driver root for MT8192 audio: defines FE DAI capabilities, DAPM graph for MEMIF endpoints, MEMIF/IRQ metadata tables, regmap volatility rules, IRQ handling, runtime PM, and probe/remove flow.
- Important symbols: `mt8192_memif_dai_driver[]` declares the user-visible FE streams; `memif_data[]` and `irq_data[]` map logical endpoints to hardware registers; `mt8192_afe_runtime_resume()` restores clocks/regcache and enables AFE; `mt8192_afe_pcm_dev_probe()` wires everything together and registers the component.
- Dependencies: Mediatek common AFE framework (`mtk_afe_*` helpers), runtime PM, reset controller, reserved memory, regmap syscon attachment, and the local clock/GPIO/control/DAI helpers.
- Integration role: all other files plug into this one. Probe allocates `struct mtk_base_afe`, calls `mt8192_init_clock()`, registers each DAI block, combines sub-DAIs, and exposes the final ALSA SoC component.
- Risks: `mt8192_afe_pcm_dev_remove()` can double-hit clock disable paths because runtime suspend already disables clocks; regcache sync return value is ignored on resume; the IRQ handler logs an error even for some “no active MCU IRQ” cases and then clears status; the very large `memif_data[]`/`irq_data[]` tables are correctness-critical and hard to audit.
- Study note: `mt8192_is_volatile_reg()` is essential to regcache behavior because many monitor/current-pointer registers must not be cached while power is off.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-adda.c`
- Implements analog/digital ADDA endpoints: playback, capture, AP DMIC capture, CH34 variants, sidetone filter control, MTKAIF protocol/delay programming, and related DAPM routes.
- Important symbols: `mtk_dai_adda_hw_params()` programs DL/UL sample-rate-dependent registers; `mtk_adda_ul_event()`/`mtk_adda_ch34_ul_event()` switch GPIOs and DMIC mode; `mtk_adda_mtkaif_cfg_event()` applies protocol-2 clock/phase delay settings; `mtk_stf_event()` loads sidetone FIR coefficients based on current UL rate.
- Dependencies: clock helpers, GPIO request API, interconnection IDs, `mtk-dai-adda-common.h` rate helpers, and regmap-heavy register programming.
- Integration role: provides the codec-adjacent DAI block inside the AFE, bridging MEMIF routes to MTKAIF, AP DMIC, DAC/ADC engines, and sidetone.
- Risks: one visible routing inconsistency is in `mtk_adda_dl_ch4_mix[]`, where `"DL6_CH2"` uses source ID `I_DL6_CH1`; several event paths change persistent calibration/config bits based on string-matched widget names; sidetone coefficient loading has a bounded retry loop but only warns on failure.
- Study note: the driver supports both standard ADDA and an “ADDA6/CH34” path, and some capture behavior depends on runtime flags stored in `mt8192_afe_private` rather than static DT-only configuration.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-i2s.c`
- Implements all I2S-family digital links plus the special Connsys I2S capture path, including DAI definitions, DAPM routes, per-port state, MCLK/APLL selection, optional low-jitter mode, tinyconn routing, and clock-sharing support.
- Important symbols: `struct mtk_afe_i2s_priv` stores per-port rate, low-jitter flag, sharing relationship, and MCLK state; `mtk_dai_i2s_config()` writes the port-specific `AFE_I2S_CON*` register; `mtk_dai_i2s_set_sysclk()` validates/exported MCLK requests against available APLLs; `mt8192_dai_i2s_set_share()` links two ports so one can reuse another’s clocking.
- Dependencies: local clock/GPIO helpers, rate-transform helpers, interconnection IDs, ALSA DAPM dynamic route callbacks, and Connsys ASRC registers.
- Integration role: this file is the main digital serial bus block for external codecs and other data sources/sinks. It consumes the clock framework heavily through APLL and MCK DAPM supplies.
- Risks: behavior is string-name driven in several helpers (`get_i2s_id_by_name()`, `strstr`-based event register selection), which is fragile if widget/control names change; `mt8192_dai_i2s_set_share()` does no cycle/conflict validation; MCLK/HD/APLL conditional routing depends on state written earlier into `dai_priv[]`.
- Study note: “share” logic is implemented in DAPM route predicates, not just in hw_params, so clock enable and low-jitter supply decisions can follow the linked port automatically.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-pcm.c`
- Implements two PCM modem-style DAIs with dedicated playback/capture routing, simple enable supplies, and hw_params programming for `PCM_INTF_CON1` and `PCM2_INTF_CON`.
- Important symbols: the many `mtk_pcm_*_mix[]` tables model the modem/AFE interconnect topology; `mtk_dai_pcm_hw_params()` builds the register bitfields for PCM1 and PCM2 modes.
- Dependencies: shared rate-transform logic and interconnection IDs.
- Integration role: connects AFE streams to modem-facing PCM interfaces (`MD1_TO_AFE`, `MD2_TO_AFE`, `AFE_TO_MD1`, `AFE_TO_MD2`) and exposes them as ALSA DAIs.
- Risks: hw_params returns early if playback or capture widget is already active, so reconfiguration while active is silently skipped; both `mtk_pcm_en_event()` and `mtk_dai_pcm_hw_params()` log at `dev_info`, which may be noisy on normal stream activity.
- Study note: PCM1 and PCM2 differ materially in register layout and framing bits even though the ALSA-facing capabilities look similar.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-tdm.c`
- Implements the TDM/HDMI-style playback path: HDMI channel muxing, TDM formatting, BCK/MCK control, DAPM wiring, and sysclk/fmt negotiation.
- Important symbols: `struct mtk_afe_tdm_priv` caches output mode, clock inversion, BCK/MCK IDs/rates, and MCLK multiple; `mtk_dai_tdm_hw_params()` computes BCK/MCLK, programs `AFE_TDM_CON1/2`, and sets HDMI channel count; `mtk_dai_tdm_set_fmt()` translates ALSA DAIFMT into internal TDM mode/inversion state.
- Dependencies: clock helpers for APLL and MCK/BCK generation, GPIO request API, interconnection routing to `HDMI`, and ALSA DAI format callbacks.
- Integration role: acts as the multi-channel digital playback backend, reusing the HDMI MEMIF as source material and outputting via TDM pads.
- Risks: `get_tdm_id_by_name()` always returns `MT8192_DAI_TDM`, so name-based dispatch is currently hardcoded to one instance; `mtk_dai_tdm_hw_params()` warns on impossible BCK/MCLK relationships but mostly continues; `mtk_dai_tdm_cal_mclk()` return value is ignored in the default-MCLK path; `bck_invert` only sets the inversion bit and does not explicitly clear it when false.
- Study note: the code can pack fewer logical channels into wider TDM transport slots via `get_tdm_ch_per_sdata()` and explicit `AFE_TDM_CON2` channel-start mapping.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-interconnection.h`
- Defines the symbolic input-port IDs used throughout DAPM mixer tables and connection register programming.
- Important symbols: low-numbered `I_*` constants map to the base connection space; `I_32_OFFSET` and the later `I_*` macros represent ports in the secondary connection-bank numbering.
- Dependencies: heavily used by `mt8192-dai-adda.c`, `mt8192-dai-i2s.c`, and `mt8192-dai-pcm.c`.
- Integration role: this header is the shared routing vocabulary that lets DAPM mix tables describe which upstream signal can feed which hardware connection bit.
- Study note: because these values are consumed directly by `SOC_DAPM_SINGLE_AUTODISABLE()` declarations, any mismatch with hardware register layout would corrupt the audio graph without type-level protection.
