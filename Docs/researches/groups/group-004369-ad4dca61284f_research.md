## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-mt6359.c`
Purpose: MT8188 ALSA SoC machine driver that assembles FE/BE DAI links, DAPM topology, jack handling, codec-specific init, and SOF stream bridging for several board variants (`mt6359` EVB, `nau8825`, `rt5682s`, `es8326`).

- Important symbols/config:
  - Board/codec flags: `NAU8825_HS_PRESENT`, `RT5682S_HS_PRESENT`, `ES8326_HS_PRESENT`, `MAX98390_TWO_AMP`.
  - FE/BE topology is mostly data-driven via `SND_SOC_DAILINK_DEFS(...)`, `mt8188_mt6359_dai_links[]`, and the DAI-link enum indexes.
  - SOF integration is declared in `g_sof_conn_streams[]` and attached via `mt8188_sof_priv`.
  - Card variants are expressed as `mtk_soundcard_pdata` instances selected by DT compatibles in `mt8188_mt6359_dt_match[]`.
- Dependencies:
  - ALSA SoC core (`sound/soc.h`, jack/DAPM APIs), PM runtime, regmap access.
  - MediaTek common soundcard/platform helpers (`mtk_soundcard_common_probe`, `mtk_soc_card_data`, `mtk_base_afe`).
  - External codec drivers/interfaces: `mt6359`, `mt6359-accdet`, `nau8825`, `rt5682`, and MAX98390 naming conventions.
- Integration role:
  - `mt8188_mt6359_soc_card_probe()` rewrites prelinked BE entries at probe time based on populated codecs and board flags, attaching per-codec `.ops`, `.init`, and `.exit`.
  - `mt8188_mt6359_mtkaif_calibration()` performs runtime MTKAIF phase search using topckgen monitor registers, then stores results in `afe_priv->mtkaif_params`.
  - Jack creation is split by sink/source type: headset via `mt8188_mt6359_accdet_init()` or `mt8188_headset_codec_init()`, display outputs via `mt8188_hdmi_codec_init()` / `mt8188_dptx_codec_init()`.
  - Codec hw-params callbacks program clocks/TDM slots for DPTX, MAX98390, NAU8825, RT5682S, ES8326, and verify AFE PM state for SOF BEs.
- Risks:
  - Probe logic is stringly typed (`strcmp` on DAI-link names and codec DAI names); renames silently break init binding.
  - MAX98390 slot programming depends on exact component names like `"max98390.0-0038"`; bus/address changes would desynchronize routing.
  - MTKAIF calibration loops until monitor bits converge or 10k iterations; failures degrade to phase `0` while returning success from probe/init path.
  - `mt8188_fixup_controls()` removes the default `"Headphone"` DAPM widget/control if external headset codecs are present; this assumes control/widget names remain stable.
- Study notes:
  - Read this as a policy layer over a mostly generic MediaTek soundcard framework: static base card, then probe-time mutation based on DT-selected board data.
  - The FE links expose PCM endpoints; BE links represent physical/internal transports (MT6359, ETDM, DPTX, SOF DMA bridges).
  - The file is a good map of which external codecs are expected on MT8188 and how their clocks/jacks diverge.

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-reg.h`
Purpose: register-definition header for the MT8188 audio frontend (AFE), exposing raw offsets plus many bitfield masks/shifts used by low-level drivers.

- Important symbols/config:
  - Massive register-address catalog: top control/status, IRQs, memifs (`AFE_DL*`, `AFE_UL*`), connection matrices (`AFE_CONN*`), secure-mask mirrors, ETDM, GASRC, SPDIF, ADDA, DMIC, MTKAIF.
  - `AFE_MAX_REGISTER` is pinned to `AFE_CONN183_6`, likely bounding regmap access.
  - Bitfield groups define programming model for power domains (`AUDIO_TOP_CON*`), gains, PCM interface, DMIC, ETDM coworking/format, DPTX, ADDA UL/DL, MTKAIF, GASRC tuning.
- Dependencies:
  - Linux bit macros (`BIT`, `GENMASK`) assumed from includers; this header itself is standalone.
  - Consumed by MT8188 AFE/DAI/clock code, but usage sites are outside the prompt except for MTKAIF-related addresses echoed in the machine driver.
- Integration role:
  - Serves as the authoritative ABI between driver code and MT8188 audio hardware register map.
  - The duplicated numbered register families (`AFE_CONN*`, `AFE_SECURE_MASK_CONN*`, `_5`, `_6`) imply multiple connection-bank pages and secure/non-secure overlays.
- Risks:
  - This is hand-maintained, high-volume constant data; off-by-one or copy/paste errors are hard to spot and propagate directly into hardware programming.
  - Naming consistency matters: consumers will rely on semantic prefixes like `*_MASK`, `*_SHIFT`, `*_VAL`; any mismatch causes subtle register writes.
  - No inline documentation beyond group comments, so semantics of many connection registers must be learned from usage sites or hardware docs.
- Study notes:
  - Treat it as a hardware map, not logic. The value is in grouping: power/clocking, memifs, routing matrix, ETDM, GASRC, secure masks.
  - For behavioral understanding, pair each macro family with its writer functions in the relevant MT8188 source files.

## `sources/bpf-next/sound/soc/mediatek/mt8189/Makefile`
Purpose: kernel build wiring for the MT8189 ASoC drivers.

- Important symbols/config:
  - Adds common include path with `subdir-ccflags-y += -I$(srctree)/sound/soc/mediatek/common`.
  - Aggregates platform-driver objects into `snd-soc-mt8189-afe-objs`.
  - Exposes two config-controlled modules: `CONFIG_SND_SOC_MT8189` for the AFE platform driver and `CONFIG_SND_SOC_MT8189_NAU8825` for the machine driver.
- Dependencies:
  - Kernel kbuild object aggregation and the shared MediaTek common headers under `sound/soc/mediatek/common`.
- Integration role:
  - Defines the compilation unit boundaries: clock control (`mt8189-afe-clk.o`) is part of the core AFE object, not a separate module.
  - Shows current platform scope: ADDA, I2S, PCM, and TDM DAIs are included; only one visible machine driver target here is `mt8189-nau8825.o`.
- Risks:
  - Build composition is manual; missing an object here silently drops functionality at link time.
  - The common include path is broad and can hide include coupling across Mediatek subtrees.
- Study notes:
  - This is the quickest index of the MT8189 driver surface present in-tree.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-clk.c`
Purpose: MT8189 AFE clock-control implementation covering generic clock helpers, APLL mux/tuner sequencing, master-clock setup, top clock gating, and initial clock acquisition.

- Important symbols/config:
  - `mck_div[]` maps logical MCK IDs to mux/divider clock IDs; `MT8189_TDMOUT_BCK` has no mux (`m_sel_id = -1`).
  - `aud_clks[]` is the string table used by `devm_clk_get()`; enum order in headers must match this array exactly.
  - Helper stack:
    - exported generic wrappers: `mt8189_afe_enable_clk()`, `mt8189_afe_disable_clk()`
    - local helpers for `clk_set_rate`, `clk_set_parent`
    - top-CG translation helpers: `get_top_cg_reg/mask/on_val/off_val`
  - APLL flow:
    - `apll1_mux_setting()` / `apll2_mux_setting()`
    - `mt8189_apll1_enable/disable()`, `mt8189_apll2_enable/disable()`
    - `mt8189_get_apll_by_rate()` uses `rate % 8000` to split 44.1k vs 48k families.
- Dependencies:
  - Linux `clk`, `regmap`, `syscon`; MT8189 platform-private state from `mt8189-afe-common.h` and constants from `mt8189-afe-clk.h`/`mt8189-reg.h`.
  - Assumes tuner-field macros such as `XTAL_EN_128FS_SEL_MASK_SFT` come from the register header.
- Integration role:
  - Provides the platform’s reusable clock API for DAI drivers to request APLL/MCK resources.
  - `mt8189_init_clock()` allocates the `clk` array, resolves every named clock, forces APLL muxes back to `clk26m` via `mt8189_afe_disable_apll()`, then enables always-on peripheral clocks.
  - `mt8189_afe_enable_reg_rw_clk()`/`disable_reg_rw_clk()` provide a minimal bus/audio source path for register/SRAM access outside full-stream enablement.
- Risks:
  - Error handling is mixed quality: some functions propagate failures carefully, but `mt8189_afe_enable_reg_rw_clk()` ignores return values entirely.
  - `mt8189_afe_disable_apll()` temporarily enables mux clocks just to repoint parents; rollback assumes previous parent topology and may not preserve external changes.
  - `mt8189_mck_enable()` does not explicitly enable the underlying APLL; callers must sequence APLL activation separately.
  - `get_top_cg_*()` returning `0` on unknown `cg_type` can turn logic bugs into writes against register `0x0`.
- Study notes:
  - The file is organized around clock domains, not DAIs. Understand it in layers: raw clk API wrappers, top-CG register abstraction, APLL family control, then per-interface MCK setup.
  - The comments reveal intended sample-rate families: APLL1 for 44.1k-derived clocks, APLL2 for 48k-derived clocks.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-clk.h`
Purpose: public clock-control interface and clock-ID namespace for the MT8189 AFE driver family.

- Important symbols/config:
  - APLL identifiers and names: `APLL1_W_NAME`, `APLL2_W_NAME`, `MT8189_APLL1`, `MT8189_APLL2`.
  - Clock-ID enum defines the index contract for `afe_priv->clk[]`; ordering must match `aud_clks[]` in the `.c` file.
  - Public API covers MCK control, APLL selection/rates, init, raw clk enable/disable helpers, and main/reg-RW clock management.
- Dependencies:
  - Forward declarations for `struct mtk_base_afe` and `struct clk`; implementation in `mt8189-afe-clk.c`.
- Integration role:
  - Shared contract consumed by other MT8189 source files when they need clock or MCK operations.
  - Encodes the clock topology as driver-visible enum values rather than opaque handles.
- Risks:
  - The header and `aud_clks[]` must stay perfectly synchronized; enum drift causes wrong clock lookups with no compile-time protection.
  - API naming is broad (`enable_main_clock`, `enable_reg_rw_clk`) but semantics are implementation-specific; misuse by callers is possible without stronger documentation.
- Study notes:
  - Read together with `mt8189-afe-clk.c`; this file is mostly the index/ABI for that implementation.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-common.h`
Purpose: central MT8189 audio-platform definitions: rate enums, memif/DAI/IRQ IDs, clock-gate IDs, MCK IDs, private driver state, and DAI registration prototypes.

- Important symbols/config:
  - Rate enums exist in several encodings:
    - generic `MTK_AFE_RATE_*`
    - hardware IPM 2.0 encoded values `MTK_AFE_IPM2P0_RATE_*`
    - reduced memif/PCM rate enums
  - Resource namespaces:
    - memifs and DAIs in a single enum (`MT8189_MEMIF_*`, then `MT8189_DAI_*`)
    - IRQ IDs (`MT8189_IRQ_*`) plus custom IRQs (`MT8189_CUS_IRQ_*`)
    - audio clock-gate IDs (`MT8189_AUDIO_*`, `MT8189_CG_*`, `MT8189_PDN_*`)
    - MCK IDs (`MT8189_*_MCK`)
  - `struct mt8189_afe_private` stores:
    - resolved clocks and PMIC regmap
    - per-DAI private pointers
    - MTKAIF protocol/calibration state
    - ADDA/vs1 voting booleans
    - MCK rates and channel-merge settings
- Dependencies:
  - Includes `mt8189-reg.h` and shared MediaTek base AFE header `../common/mtk-base-afe.h`.
  - Registration prototypes imply separate implementation files for ADDA/I2S/PCM/TDM.
- Integration role:
  - This is the shared in-memory schema for the whole MT8189 driver stack; clock code, PCM code, and DAI code all key off these enums and `platform_priv`.
  - The `dai_priv[]` array suggests per-DAI extension objects managed by registration helpers.
- Risks:
  - Several enums are externally coupled to array indexes and register programming tables; reordering is a behavioral change.
  - MTKAIF calibration arrays are size `4`, but visible machine-driver logic elsewhere may only use subsets; consumers must agree on lane meaning.
  - Boolean power/voter fields (`is_adda_dl_on`, `is_mt6363_vote`, etc.) imply cross-file stateful coordination that can be fragile if not updated consistently.
- Study notes:
  - This header is the best entry point for MT8189 driver architecture: it reveals all logical endpoints and the shape of the driver-private state before reading implementation files.
