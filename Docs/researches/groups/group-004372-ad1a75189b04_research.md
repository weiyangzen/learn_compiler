## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-mt6359-rt1015-rt5682.c`
- Purpose: MT8192 ALSA SoC machine driver for several board variants combining MT6359 with RT1015/RT1015P speakers, RT5682/RT5682S headset codec, and optional HDMI/TDM output.
- Important symbols/config: card/of names (`RT1015*_CARD_NAME`, `*_OF_NAME`), jack IDs, DAPM widgets/routes/controls, `mt8192_mt6359_dai_links[]` FE/BE topology, PCM constraints (playback fixed to 48 kHz, capture allows 8 kHz to 192 kHz), and per-variant `mtk_soundcard_pdata`.
- Dependencies: ALSA SoC core, RT1015/RT5682/MT6359 codec APIs, MediaTek common soundcard helpers, AFE GPIO/clock/regmap state, DT properties `speaker-codecs`, `headset-codec`, and optional `mediatek,hdmi-codec`.
- Integration role: binds runtime DAI links to actual codecs, calibrates MTKAIF during primary codec init, sets codec PLL/sysclk/TDM slots in BE `hw_params`, creates headset/HDMI jacks, and switches legacy DT-described BE codecs into the generic link array.
- Risks: `mt8192_mt6359_mtkaif_calibration()` logs failures but always returns `0`; `pm_runtime_get_sync()` is unchecked; legacy probe hard-fails if `speaker-codecs` or `headset-codec` are absent; `Capture_2` uses `mtk_soundcard_common_playback_ops` despite being capture-only; BE fixup forces `S24_LE`, so mismatched codec expectations are hidden rather than negotiated.
- Study notes: read this as three layers: static FE/BE graph, per-variant card wiring, and runtime DT patch-up. The RT1015 path is selected by inspecting `dai_name == "rt1015-aif"` and then attaching `mt8192_rt1015_i2s_ops`.

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-reg.h`
- Purpose: hardware register ABI header for MT8192 audio; defines bitfields and absolute offsets for AFE, ADDA, MEMIF, IRQ, I2S, TDM, HDMI, MTKAIF, ASRC, sidetone, and secure-routing blocks.
- Important symbols/config: `_SFT`/`_MASK`/`_MASK_SFT` bit macros, register offsets like `AFE_DAC_CON0`, `AFE_AUD_PAD_TOP`, `AFE_IRQ_MCU_*`, `AFE_TDM_CON*`, and global bounds/constants `AFE_MAX_REGISTER`, `AFE_IRQ_STATUS_BITS`, `AFE_IRQ_CNT_MASK`.
- Dependencies: consumed by low-level MT8192 driver code through `regmap_update_bits()`/`regmap_read()`; this file itself is data-only and forms part of the SoC-to-driver hardware contract.
- Integration role: central source of truth for register programming, especially relevant to the machine-driver calibration path shown above (`AFE_AUD_PAD_TOP`) and any DMA/IRQ/memif control logic elsewhere in the MT8192 stack.
- Risks: macro namespace is very flat and many names are reused across different register sections (`BCK_INV_*`, `INV_LRCK_*`, `I2S_ONOFF_NOT_RESET_CK_ENABLE_*`), which is easy to misuse during maintenance; wrong values here would silently corrupt hardware programming across the whole driver family.
- Study notes: the file is easiest to navigate by block: first bitfields grouped by register, then the register address map near the bottom. The memif control registers and `AFE_DAC_CON0` bits line up directly with the FE/BE names in the MT8192 machine driver.

## `sources/bpf-next/sound/soc/mediatek/mt8195/Makefile`
- Purpose: Kbuild wiring for MT8195 audio support.
- Important symbols/config: `snd-soc-mt8195-afe-y` aggregates the platform driver objects; `obj-$(CONFIG_SND_SOC_MT8195)` emits the AFE core module; `obj-$(CONFIG_SND_SOC_MT8195_MT6359)` emits the MT6359 machine driver.
- Dependencies: standard kernel Kbuild and the listed `.o` sources; feature gating is entirely by Kconfig symbols.
- Integration role: separates reusable SoC AFE support from the board/machine driver, so clock, PCM, ADDA, ETDM, and PCM DAI code are linked into `snd-soc-mt8195-afe.o`.
- Risks: enum/object changes must stay synchronized with this list; missing a source here yields link-time omissions rather than compile-time interface errors.
- Study notes: this file establishes the compile boundary for the rest of the MT8195 files in this work item.

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-clk.c`
- Purpose: MT8195 audio clock-control implementation, including devm clock lookup, generic clk helpers, top clock-gate programming, AFE master enable, and APLL tuner setup/reference counting.
- Important symbols/config: `aud_clks[]` name table indexed by `MT8195_CLK_*`; `mt8195_afe_tuner_cfg` and `mt8195_afe_tuner_cfgs[]` describe per-APLL tuner registers/defaults; public helpers include `mt8195_afe_init_clock()`, `mt8195_afe_enable_main_clock()`, `mt8195_afe_enable_reg_rw_clk()`, and MCLK source selection helpers.
- Dependencies: Linux clk API, regmap, `mt8195_afe_private` from `mt8195-afe-common.h`, register constants from `mt8195-reg.h`, and `mt8195_audsys_clk_register()` for audsys-side registration.
- Integration role: shared infrastructure for PCM/DAI drivers to turn on register access, timing domains, AFE core clocks, and codec-facing MCLK/APLL sources; the exported `enable/disable_clk` wrappers are utility entry points for other MT8195 audio code.
- Risks: `aud_clks[]` must stay perfectly aligned with the enum in the header; most batch enable/disable paths ignore return values from helper calls; tuner refcount underflow is only clamped after decrement; only PLL1/PLL2 have explicit clock-gate handling even though configs exist for PLL3-PLL5; `enable_main_clock()` has no visible refcounting despite private fields existing for that elsewhere.
- Study notes: the file has three conceptual layers: clock discovery, thin clk wrappers, and SoC policy sequences. Rate policy is simple: multiples of 8 kHz use APLL1, others use APLL2.

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-clk.h`
- Purpose: public clock-control interface and enum definitions for MT8195 audio code.
- Important symbols/config: clock IDs (`MT8195_CLK_*`), MCLK source selectors (`MT8195_MCK_SEL_*`), audio PLL IDs (`MT8195_AUD_PLL*`), and prototypes for initialization, clk manipulation, parent/rate selection, and main/reg-rw clock sequences.
- Dependencies: forward declarations of `struct mtk_base_afe` and `struct clk`; implemented by `mt8195-afe-clk.c`.
- Integration role: indexing contract for `afe_priv->clk[]` and the shared header other MT8195 DAI/PCM code uses to request clocks or compute MCLK source/rate decisions.
- Risks: enum order is ABI-like inside the driver because it indexes `aud_clks[]`; `MT8195_MCK_SEL_*` exposes more selectors than `mt8195_afe_get_mclk_source_clk_id()` currently handles, so callers must not assume all selectors resolve to a source clock.
- Study notes: when tracing any MT8195 clock use, start from the enum ID here, then find its string in `aud_clks[]`, then look for the caller’s enable/set-parent sequence in the `.c` file.

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-common.h`
- Purpose: central MT8195 audio-private definitions shared across the AFE platform code and DAI drivers.
- Important symbols/config: contiguous DAI/memif/io enums (`MT8195_AFE_MEMIF_*`, `MT8195_AFE_IO_*`), top clock-gate IDs, IRQ IDs, ETDM enable bit positions, MTKAIF MISO lane count, `struct mtkaif_param`, and `struct mt8195_afe_private`.
- Dependencies: ALSA SoC types, regmap, Linux list support, and MediaTek base AFE infrastructure from `../common/mtk-base-afe.h`.
- Integration role: defines the indexing model for per-DAI private storage, per-IRQ timing metadata, topckgen access, runtime clock arrays, and MTKAIF calibration state that other MT8195 units will fill and consume.
- Risks: many arrays depend on enum contiguity and exact `*_NUM` math; any reordering breaks private indexing silently. `afe_on_ref_cnt` and `top_cg_ref_cnt[]` indicate shared-resource accounting, but the shown clock code does not use them directly, so ownership likely spans multiple files.
- Study notes: treat this header as the SoC-private schema. The `MT8195_SOC_ENUM_EXT` macro is a convenience wrapper for mixer controls that stores a device ID plus enum metadata in `private_value`.
