## `sources/bpf-next/sound/soc/intel/boards/cht_bsw_rt5672.c`
- Purpose: Cherry Trail/Braswell ASoC machine driver for RT5672/RT5670 codec boards; defines FE/BE DAI links, DAPM graph, jack handling, suspend/resume hooks, and probe-time ACPI/clock fixups.
- Important symbols/config: `struct cht_mc_private` stores jack, codec ACPI name, `mclk`, and SSP0/SSP2 selection; `platform_clock_control()` switches codec PLL/sysclk between platform MCLK and internal RCCLK; `cht_codec_fixup()` forces 48 kHz stereo and chooses 16-bit SSP0 vs 24-bit SSP2; probe rewrites codec name from ACPI HID and optionally swaps CPU DAI to `ssp0-port`.
- Dependencies/integration: Uses RT5670 codec helpers (`rt5670_sel_asrc_clk_src`, jack suspend/resume, jack detect), Intel quirk helpers (`soc_intel_is_byt`, `snd_soc_acpi_sof_parent`), ACPI GPIO mapping, and `pmc_plt_clk_3` MCLK. Card naming diverges for SOF vs non-SOF parent.
- Risks/study notes: Global `snd_soc_card_cht` and `cht_dailink[]` are mutated during probe, so correctness relies on effectively single-board instantiation. Clock sequencing is delicate: MCLK is enabled/disabled around PLL/sysclk setup and around rate changes. The file also hardcodes `RT5672_I2C_DEFAULT` then patches it dynamically, so codec enumeration path matters.

## `sources/bpf-next/sound/soc/intel/boards/ehl_rt5660.c`
- Purpose: Elkhart Lake machine driver for RT5660 plus DMIC and optional iDisp HDMI backends.
- Important symbols/config: `struct sof_card_private` here only tracks HDMI PCM list and `idisp_codec`; `rt5660_hw_params()` programs codec sysclk from PLL1 and PLL source from BCLK (`rate * 50 -> rate * 512`); `hdmi_link_init()` downgrades HDMI codec links to dummy codecs when `codec_mask` lacks `IDISP_CODEC_MASK`.
- Dependencies/integration: Depends on `hda_dsp_common.c` for HDMI mixer/control creation and on static DAI link definitions for SSP0, DMIC01/16k, and four HDMI outputs. `card_late_probe()` only builds HDMI controls if the first HDMI runtime was captured and iDisp is present.
- Risks/study notes: `HDMI_LINK_START`/`HDMI_LINE_END` index math assumes stable layout of `ehl_rt5660_dailink[]`. HDMI control build uses the first tracked HDMI codec DAI component only. This is a small board-specific file compared to later generic SOF board-helper flow.

## `sources/bpf-next/sound/soc/intel/boards/hda_dsp_common.c`
- Purpose: Shared HDMI helper for Intel HDA/SOF machine drivers; maps topology FE HDMI PCMs onto HDA codec HDMI converters, then asks the HDA codec driver to expose controls.
- Important symbols/config: `hda_dsp_hdmi_pcm_handle()` scans card runtimes, skipping BE/no-playback links, and matches FE PCMs whose `spcm->id` contains `"HDMI"`; `hda_dsp_hdmi_build_controls()` walks `hcodec->pcm_list_head`, assigns `hpcm->pcm/device`, powers display on/off around `snd_hda_codec_build_controls()`.
- Dependencies/integration: Requires `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC`; uses `hdac_hda_priv`, `hda_codec`, `snd_hdac_display_power()`, and is exported under namespace `SND_SOC_INTEL_HDA_DSP_COMMON`.
- Risks/study notes: FE/BE mapping is name/order sensitive: converter index `i` is matched to the Nth FE HDMI PCM found by string scan. If topology naming or ordering changes, mixer control mapping can silently drift. Outside the config guard, no implementation exists.

## `sources/bpf-next/sound/soc/intel/boards/hda_dsp_common.h`
- Purpose: Public header for the shared HDMI helper.
- Important symbols/config: Declares `hda_dsp_hdmi_build_controls()` when `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC` is enabled; otherwise provides an inline stub returning `-EINVAL`.
- Dependencies/integration: Pulls in HDA codec/i915 and `hdac_hda.h` types so board drivers can include one header regardless of config.
- Risks/study notes: Callers must tolerate `-EINVAL` on builds without HDA audio codec support; many machine drivers explicitly do so via late-probe gating.

## `sources/bpf-next/sound/soc/intel/boards/hsw_rt5640.c`
- Purpose: Haswell/Lynx Point machine driver for RT5640, using FE DPCM links plus a single SSP0 codec BE.
- Important symbols/config: `codec_link_hw_params_fixup()` constrains BE params to 48 kHz stereo 16-bit; `codec_link_hw_params()` sets codec sysclk to fixed 12.288 MHz MCLK and updates codec register `0x83` for filter/clock config; `card_dai_links[]` defines System/Offload/Loopback FEs and one I2S/CBC_CFC codec BE.
- Dependencies/integration: Uses `snd_soc_fixup_dai_links_platform_name()` against ACPI platform data and the RT5640 codec header. Card is fully routed via simple DAPM widgets/routes.
- Risks/study notes: Register write `snd_soc_component_update_bits(..., 0x83, ...)` is codec-specific and opaque without the codec driver. Probe mutates the global `hsw_rt5640_card` platform binding. The file ends `module_platform_driver(hsw_rt5640_driver)` without a visible semicolon in the excerpt, which is worth checking in real source formatting.

## `sources/bpf-next/sound/soc/intel/boards/skl_hda_dsp_generic.c`
- Purpose: Generic SKL+ HDA/SOF machine driver that delegates most topology construction to `sof_board_helpers`.
- Important symbols/config: `skl_hda_get_board_quirk()` derives BT-offload SSP from `bt_link_mask`; `HDA_LINK_ORDER`/`HDA_LINK_IDS` override generic board-helper link ordering/IDs; `skl_hda_add_dai_link()` suppresses HDMI PCM links when iDisp is absent; `skl_set_hda_codec_autosuspend_delay()` finds `ehdaudio0D0` codec and sets power-save to 1000 ms.
- Dependencies/integration: Uses `sof_intel_board_get_ctx()`, `sof_intel_board_set_dai_link()`, `sof_intel_board_card_late_probe()`, plus SOF HDA macros from `../../sof/intel/hda.h`. Optional `cfg-dmics:%d` component string is emitted from `mach_params.dmic_num`.
- Risks/study notes: Link-order and BE-ID overrides couple this generic driver tightly to expected topology BE numbering. Autosuspend setup depends on codec name substring matching and only configures the first HDA codec found.

## `sources/bpf-next/sound/soc/intel/boards/sof_board_helpers.c`
- Purpose: Central helper layer for many Intel SOF machine drivers; dynamically builds BE DAI links for codecs, amps, DMIC, HDMI, BT offload, HDMI-in, and HDA external codecs.
- Important symbols/config: `sof_intel_board_card_late_probe()` centralizes HDMI control creation; `dmic_init()`/`hda_init()` add reusable DAPM controls/routes; `set_*_link()` family allocates and fills `snd_soc_dai_link` objects; `calculate_num_links()` and `sof_intel_board_set_dai_link()` implement dynamic link creation from `sof_card_private`; `sof_intel_board_get_ctx()` infers codec/amp types and board ports from ACPI and quirk bitfields.
- Dependencies/integration: Depends on `snd_soc_acpi_intel_detect_*`, Intel CPU-family helpers, `hda_dsp_common`, and bitfield macros from `sof_board_helpers.h`. Exported functions are namespace-scoped for reuse by board drivers.
- Risks/study notes: This file is the main policy engine; many drivers are thin wrappers over it. Correctness depends on `link_order_overwrite`/`link_id_overwrite` matching topology expectations. Platform component name is global static storage and is later rewritten by callers via `snd_soc_fixup_dai_links_platform_name()`.

## `sources/bpf-next/sound/soc/intel/boards/sof_board_helpers.h`
- Purpose: Shared quirk/bitfield definitions and `sof_card_private` contract for SOF Intel board helpers.
- Important symbols/config: Encodes SSP port fields, HDMI capture mask, HDMI count, BT-offload presence, link ordering (`SOF_LINK_ORDER`) and explicit BE IDs (`SOF_LINK_IDS`). `struct sof_card_private` bundles headset jack, HDMI state, detected codec/amp types, SSP assignments, dynamic link pointers, ordering overrides, and per-codec private unions.
- Dependencies/integration: Includes `sound/soc-acpi-intel-ssp-common.h` for codec enums and `sof_hdmi_common.h` for HDMI state.
- Risks/study notes: Bit allocations are core ABI between board ID tables and helper logic; a bad quirk value misbuilds the entire card. The unionized per-codec private state means board drivers must interpret only the matching branch.

## `sources/bpf-next/sound/soc/intel/boards/sof_cirrus_common.c`
- Purpose: Shared helpers for Cirrus CS35L41/CS35L53 speaker-amp integrations on SOF boards.
- Important symbols/config: `cs35l41_init()` adds 4-position speaker widgets/routes/controls; `cs35l41_hw_params()` derives BCLK via `sof_dai_get_bclk()`, programs both DAI and component sysclk, and sets per-amp channel maps; `cs35l41_compute_codec_conf()` discovers ACPI instances `CSC3541` UIDs 0-3 and maps them to fixed prefixes `WL/WR/TL/TR`.
- Dependencies/integration: Exports `cs35l41_set_dai_link()` and `cs35l41_set_codec_conf()`; depends on ACPI enumeration and Cirrus codec constants from `cs35l41.h`.
- Risks/study notes: Global arrays `cs35l41_components` and `cs35l41_codec_conf` are populated at runtime. Discovery expects 2 or 4 amps; other counts only warn. UID-to-position mapping is hardcoded and is part of platform convention.

## `sources/bpf-next/sound/soc/intel/boards/sof_cirrus_common.h`
- Purpose: Header exposing CS35L41 helper entry points and canonical ACPI-based device naming macros.
- Important symbols/config: Defines `CS35L41_CODEC_DAI` and four `"i2c-<HID>:0N"` device-name macros; declares `cs35l41_set_dai_link()` and `cs35l41_set_codec_conf()`.
- Dependencies/integration: Relies on `CS35L41_ACPI_HID` from Intel SSP common headers.
- Risks/study notes: Naming macros are used to build codec-conf identities; mismatch with actual enumeration would break prefix routing.

## `sources/bpf-next/sound/soc/intel/boards/sof_cs42l42.c`
- Purpose: SOF machine driver for Cirrus CS42L42 headset codec with optional Maxim speaker amp.
- Important symbols/config: `sof_cs42l42_init()/exit()` attach/detach headset jack and 4 button mappings; `sof_cs42l42_hw_params()` uses `sof_dai_get_bclk()` and sets codec sysclk directly; `sof_card_dai_links_create()` delegates generic link creation then patches the codec BE to `cs42l42_component` and the amp BE to MAX98357A or MAX98360A helpers.
- Dependencies/integration: Uses `sof_board_helpers` for topology construction and `sof_maxim_common` for speaker amps. `board_ids[]` encode SSP port, HDMI-count, and BT-offload quirks for GLK/JSL/ADL/RPL/MTL variants.
- Risks/study notes: `GLK_LINK_ORDER` overrides generic ordering because GLK only uses one DMIC BE. The driver assumes `ctx->codec_link`/`ctx->amp_link` were created by helpers; failure to match detected hardware types yields `-EINVAL`.

## `sources/bpf-next/sound/soc/intel/boards/sof_da7219.c`
- Purpose: SOF machine driver for Dialog DA7219 headset codec with optional Maxim speaker amplifiers.
- Important symbols/config: Driver-private low bits encode GLK/CML/JSL/MCLK quirks; `platform_clock_control()` toggles codec PLL in DAPM unless `pll_bypass`; `da7219_codec_init()` reads MCLK from topology, optionally enables PLL bypass for 12.288/24.576 MHz MCLK, then wires headset/lineout jack handling; `audio_probe()` rewrites link ordering and card names for legacy compatibility based on board flags and amp type.
- Dependencies/integration: Builds on `sof_board_helpers`, `sof_maxim_common`, and DA7219 codec APIs. Uses `card_late_probe()` to disable MAX98373 speaker pins after boot and to build HDMI controls.
- Risks/study notes: Quirk bit 3 (`SOF_DA7219_MCLK_EN`) changes codec clock model materially. Multiple compatibility card names are synthesized at probe, so userspace-visible card naming depends on detected amp type. `pll_bypass` state influences later DAPM clock events.

## `sources/bpf-next/sound/soc/intel/boards/sof_es8336.c`
- Purpose: SOF machine driver for ES8336/ES8326-class codecs with optional GPIO-controlled speaker/headphone muxing, DMIC, HDMI playback, and HDMI-in capture.
- Important symbols/config: Large `quirk` bitfield encodes SSP port, DMIC enable, jack-detect inversion, GPIO layout, headset mic pin swap, and HDMI-capture SSPs; `sof_es8316_init()` adds route variant for MIC1/MIC2 and headset jack; `sof_8336_trigger()` plus `pcm_pop_work_events()` manage delayed speaker/headphone GPIO switching to reduce pops; `sof_card_dai_links_create()` manually builds codec/DMIC/HDMI/HDMI-in BE links instead of using `sof_board_helpers`.
- Dependencies/integration: Uses ACPI HID fixup to rename codec device, optional software node property injection for `everest,jack-detect-inverted`, ACPI GPIO mapping tables, and `hda_dsp_common` for HDMI controls.
- Risks/study notes: This driver is heavily quirk-driven and mixes DMI, NHLT-derived SSP info, module-param override, and runtime ACPI probing. It stores state in global `quirk`, global `codec_name`, and global `sof_es8336_card`, so probe ordering matters. HDMI BE IDs intentionally shift when DMIC links are absent to match existing topologies.

## `sources/bpf-next/sound/soc/intel/boards/sof_hdmi_common.h`
- Purpose: Minimal shared HDMI state header for SOF Intel board drivers.
- Important symbols/config: Defines `IDISP_CODEC_MASK` and `struct sof_hdmi_private` with `hdmi_comp` and `idisp_codec`.
- Dependencies/integration: Embedded inside `sof_card_private` and `intel_mc_ctx`; late-probe helpers use it to decide whether and where to build HDMI controls.
- Risks/study notes: The mask constant is duplicated in several C files; consistency matters.

## `sources/bpf-next/sound/soc/intel/boards/sof_maxim_common.c`
- Purpose: Shared helper library for Maxim speaker amps: MAX98373, MAX98390, MAX98357A, and MAX98360A.
- Important symbols/config: `get_num_codecs()` counts ACPI devices; MAX98373 path builds 2-speaker DAPM, derives per-device TX masks from ACPI properties, configures TDM slots, and toggles DAPM pins on playback trigger; MAX98390 path supports 2- or 4-amp setups with optional tweeter widgets/routes and 4-slot TDM masks; MAX98357A/MAX98360A path is simpler, adding a single `Spk` widget and route.
- Dependencies/integration: Exported helper functions patch caller-owned `snd_soc_dai_link`/`snd_soc_card`; uses SOF clock helpers (`sof_dai_get_bclk`, `sof_dai_get_tdm_slots`) and Intel CPU-family checks for naming compatibility.
- Risks/study notes: Many functions trust ACPI device count and properties; invalid counts only log errors in some setters, so callers must still validate runtime behavior. MAX98373 trigger logic assumes codec component `name_prefix` maps directly to DAPM pin names.

## `sources/bpf-next/sound/soc/intel/boards/sof_maxim_common.h`
- Purpose: Public header for Maxim helper APIs and canonical device-name/DAI-name macros.
- Important symbols/config: Defines macros for MAX98373, MAX98390, MAX98357A, and MAX98360A device identities and declares corresponding `*_dai_link()` and codec-conf helpers.
- Dependencies/integration: Consumed by multiple board drivers to patch amp BE links after generic link creation.
- Risks/study notes: Several macros omit `i2c-` (e.g. MAX98357A/MAX98360A) because those codecs enumerate differently; callers need the correct helper, not just a name macro.

## `sources/bpf-next/sound/soc/intel/boards/sof_nau8825.c`
- Purpose: SOF machine driver for NAU8825 headset codec with selectable amp backends including Maxim, Nuvoton, and Realtek helpers.
- Important symbols/config: `sof_nau8825_codec_init()/exit()` manage jack wiring and button mappings; `sof_nau8825_hw_params()` sets sysclk source to FLL block and configures PLL from BCLK to `rate * 256`; `sof_card_dai_links_create()` applies codec-specific link data then switches amp link among MAX98360A, MAX98373, NAU8318, RT1015P, or RT1019P.
- Dependencies/integration: Built on `sof_board_helpers`, `sof_maxim_common`, `sof_nuvoton_common`, and `sof_realtek_common`. `board_ids[]` encode SSP codec/amp placement, HDMI count, and BT-offload presence.
- Risks/study notes: Like other helper-based drivers, all success depends on `ctx->codec_link` and optional `ctx->amp_link` being produced by helper logic. Late probe disables MAX98373 pins after boot to avoid them being left enabled.

## `sources/bpf-next/sound/soc/intel/boards/sof_nuvoton_common.c`
- Purpose: Shared helper for NAU8318 speaker amp integration.
- Important symbols/config: Adds one `Spk` DAPM widget/control/route and fills BE codec component array via `nau8318_set_dai_link()`.
- Dependencies/integration: Exported under namespace `SND_SOC_INTEL_SOF_NUVOTON_COMMON`; used by NAU8825-based boards.
- Risks/study notes: Very small helper; it assumes exactly one NAU8318 ACPI instance and does no runtime enumeration.

## `sources/bpf-next/sound/soc/intel/boards/sof_nuvoton_common.h`
- Purpose: Header for NAU8318 helper definitions.
- Important symbols/config: Defines `NAU8318_CODEC_DAI`, `NAU8318_DEV0_NAME`, and `nau8318_set_dai_link()`.
- Dependencies/integration: Relies on `NAU8318_ACPI_HID` from Intel SSP common headers.
- Risks/study notes: The DAI macro is `"nau8315-hifi"` even though the helper is named NAU8318; that mismatch is intentional in visible code and worth verifying against codec driver naming.

## `sources/bpf-next/sound/soc/intel/boards/sof_pcm512x.c`
- Purpose: SOF machine driver for PCM512x boards such as Up/Up2 HifiBerry DAC+ HAT, with optional DMIC and HDMI playback.
- Important symbols/config: `sof_pcm512x_quirk` encodes SSP port, SSP-capture enable, and DMIC enable; `sof_pcm512x_codec_init()` and startup/shutdown toggle PCM512x GPIO registers; manual `sof_card_dai_links_create()` builds codec/DMIC/HDMI links and adapts CPU DAI naming for legacy BYT/CHT vs newer platforms.
- Dependencies/integration: Uses DMI quirk table, `hda_dsp_common` for HDMI controls, and static `sof_card_private` local to this file for HDMI PCM tracking.
- Risks/study notes: Uses global `is_legacy_cpu` and mutates global `sof_audio_card_pcm512x`. HDMI is entirely disabled on BYT/CHT in late probe. `remove()` iterates components to clear a jack pointer even though this file does not visibly create one; that behavior is inherited cleanup rather than local jack logic.

## `sources/bpf-next/sound/soc/intel/boards/sof_realtek_common.c`
- Purpose: Shared helper library for multiple Realtek speaker codecs/amps: RT1011, RT1015/RT1015P, RT1308, and RT1019P.
- Important symbols/config: `get_num_codecs()` drives runtime selection; RT1011 supports 2- or 4-speaker arrangements with codec-conf variants and per-codec PLL/sysclk/TDM programming; RT1015P is a simplified auto-mode stereo amp helper; RT1015 configures PLL/sysclk/TDM from BCLK; RT1308 programs PLL/sysclk from MCLK; RT1019P is a simple 2-speaker route helper.
- Dependencies/integration: Exported helper functions mutate caller card/link structures. Uses `sof_dai_get_bclk()`/`sof_dai_get_mclk()`, Intel CPU-family checks, and codec-specific headers.
- Risks/study notes: Several helpers depend on ACPI device counts and platform family for routing/prefix compatibility. Some helpers only log invalid codec counts instead of failing immediately, so callers should inspect resulting `num_codecs`/`num_configs`.

## `sources/bpf-next/sound/soc/intel/boards/sof_realtek_common.h`
- Purpose: Header exposing Realtek helper APIs and canonical DAI/device naming macros.
- Important symbols/config: Defines macros and APIs for RT1011, RT1015P, RT1015, RT1308, and RT1019P helpers.
- Dependencies/integration: Used by headset-codec board drivers and the amp-only `sof_ssp_amp` driver.
- Risks/study notes: `RT1015P` and `RT1019P` device-name macros intentionally omit `i2c-`, matching their auto-mode enumeration style.

## `sources/bpf-next/sound/soc/intel/boards/sof_rt5682.c`
- Purpose: SOF machine driver for RT5682/RT5682S/RT5650 headset codecs with a broad set of optional speaker amps and platform quirks.
- Important symbols/config: `sof_rt5682_quirk` controls MCLK enable and SSP placement; DMI table overrides quirks for many boards; `sof_rt5682_codec_init()` configures ASRC for 24 MHz MCLK, optionally rate-programs legacy-platform MCLK, and installs headset jack callbacks; `sof_rt5682_hw_params()` selects PLL source from MCLK or BCLK, handles RT5650/RT5682/RT5682S differences, programs sysclk and 2-slot TDM width; `sof_card_dai_links_create()` chooses codec component array and amp helper.
- Dependencies/integration: Deeply tied to `sof_board_helpers`, `sof_maxim_common`, `sof_realtek_common`, and `sof_ti_common`, plus codec-specific ASRC helpers from RT5645/RT5682/RT5682S.
- Risks/study notes: This is one of the most quirk-heavy drivers; behavior changes across legacy BYT/CHT, GLK, CML, and newer platforms. Card name is rewritten for RT5650 and for compatibility SKUs. Legacy MCLK handling explicitly works around firmware-owned clock state and can fail mid-probe.

## `sources/bpf-next/sound/soc/intel/boards/sof_sdw.c`
- Purpose: Generic SOF SoundWire machine driver that composes SoundWire, SSP, DMIC, HDMI, BT-offload, and echo-reference BE links from discovered endpoints and many platform quirks.
- Important symbols/config: `sof_sdw_quirk` plus large DMI/SSID tables govern jack source, HDMI generation count, PCH DMIC, SSP ports, sidecar amps, codec mic/speaker behavior, and BT offload; `create_sdw_dailink()`/`create_sdw_dailinks()` translate parsed SoundWire endpoints into multi-CPU/multi-codec links with channel maps and optional sidecar handling; `create_*_dailinks()` adds SSP, DMIC, HDMI, BT, and loopback links; `mc_probe()` builds `asoc_sdw_mc_private`/`intel_mc_ctx`, creates links, emits `card->components` strings, and registers the card.
- Dependencies/integration: Depends heavily on `sound/soc_sdw_utils.h` helpers (`asoc_sdw_*`), `sof_sdw_hdmi.c`, and `hda_dsp_common`. It also consumes subsystem-ID quirks via `snd_pci_quirk_lookup_id()`.
- Risks/study notes: This file is the most configuration-dense piece in the set. Link creation depends on parsed endpoint metadata, DMI/SSID quirks, and runtime SoundWire topology. Several quirks are explicitly marked deprecated/no longer supported but still logged if set. The final loopback BE is intentionally always appended.

## `sources/bpf-next/sound/soc/intel/boards/sof_sdw_common.h`
- Purpose: Shared constants and small context structures for generic SOF SoundWire machine drivers.
- Important symbols/config: Defines HDMI counts, CPU DAI limits, deprecated quirk bits, SSP-port/BT-offload bitfield helpers, and `struct intel_mc_ctx` carrying HDMI state plus per-link SDW pin indices.
- Dependencies/integration: Included by both `sof_sdw.c` and `sof_sdw_hdmi.c`; pulls in `sound/soc_sdw_utils.h` and `sof_hdmi_common.h`.
- Risks/study notes: Quirk bit assignments are part of the board-ID/DMI contract; deprecated bits remain reserved and logged, so old values still influence diagnostics.

## `sources/bpf-next/sound/soc/intel/boards/sof_sdw_hdmi.c`
- Purpose: Tiny HDMI helper shim for the generic SoundWire machine driver.
- Important symbols/config: `sof_sdw_hdmi_init()` records the HDMI codec component into `intel_mc_ctx`; `sof_sdw_hdmi_card_late_probe()` validates presence and calls `hda_dsp_hdmi_build_controls()`.
- Dependencies/integration: Uses `asoc_sdw_mc_private` from the SDW utility layer and reuses the same HDA HDMI-control builder as non-SDW SOF drivers.
- Risks/study notes: Assumes the first HDMI init callback captured a valid component; late-probe returns `-EINVAL` if not.

## `sources/bpf-next/sound/soc/intel/boards/sof_ssp_amp.c`
- Purpose: SOF machine driver for amp-only SSP platforms, currently targeting RT1308 or CS35L41, with optional HDMI playback and HDMI-in.
- Important symbols/config: `SOF_HDMI_PLAYBACK_PRESENT` quirk bit gates iDisp playback links; `SSP_AMP_LINK_ORDER`/`SSP_AMP_LINK_IDS` force topology-specific BE ordering and fixed IDs; `sof_card_dai_links_create()` uses generic board-helper generation then patches only the amp BE via Cirrus or Realtek helper.
- Dependencies/integration: Relies on `sof_board_helpers`, `sof_realtek_common`, and `sof_cirrus_common`; probe disables DMIC links on non-Chromebook systems when firmware reports zero DMICs.
- Risks/study notes: If `ctx->ssp_mask_hdmi_in` is set, fixed BE IDs become mandatory to match topology. This driver does not create a headset codec link, so helper behavior is centered on amp/auxiliary links only.

## `sources/bpf-next/sound/soc/intel/boards/sof_ti_common.c`
- Purpose: Shared helper for TI TAS2563 speaker codec integration.
- Important symbols/config: Adds one `Spk` widget/control/route and patches a DAI link to use `tas2563_dai_link_components`.
- Dependencies/integration: Exported under namespace `SND_SOC_INTEL_SOF_TI_COMMON`; consumed by RT5682-based boards when `amp_type == CODEC_TAS2563`.
- Risks/study notes: Very small helper; it assumes a single aggregated TAS2563 device model.

## `sources/bpf-next/sound/soc/intel/boards/sof_ti_common.h`
- Purpose: Header for TAS2563 helper definitions.
- Important symbols/config: Defines `TAS2563_CODEC_DAI`, `TAS2563_DEV0_NAME`, and `sof_tas2563_dai_link()`.
- Dependencies/integration: Depends on `TAS2563_ACPI_HID` from Intel SSP common headers.
- Risks/study notes: Only exposes link patching, not codec-conf helpers, matching the simpler single-device model in the C file.

## `sources/bpf-next/sound/soc/intel/boards/sof_wm8804.c`
- Purpose: SOF machine driver for WM8804/HifiBerry Digi+ style S/PDIF boards, with optional Up2 GPIO clock-source control.
- Important symbols/config: `struct sof_card_private` tracks two GPIOs and cached sample rate; `sof_wm8804_hw_params()` converts requested sample rate into WM8804 MCLK divider, PLL output, status bits, and optional 44.1/48 kHz oscillator GPIO selection; DMI quirk `SOF_WM8804_UP2_QUIRK` enables GPIO lookup-table installation for Up2 hardware.
- Dependencies/integration: Uses ACPI HID fixup to rename codec instance, one SSP5 BE link, WM8804 codec clock APIs, and board-local GPIO lookup table for `INT3452:01`.
- Risks/study notes: Sample-rate caching skips reprogramming if unchanged. GPIO handling is optional except on the quirked Up2 board, where both lines are treated as required. The card is minimal: no DAPM widgets/routes beyond the BE link.

## `sources/bpf-next/sound/soc/intel/catpt/Makefile`
- Purpose: Kbuild fragment for the Intel CATPT ASoC driver.
- Important symbols/config: Builds `snd-soc-catpt.o` from `device.o dsp.o loader.o ipc.o messages.o pcm.o sysfs.o`; sets `CFLAGS_device.o := -I$(src)` so `define_trace.h` can find the local trace header; gated by `CONFIG_SND_SOC_INTEL_CATPT`.
- Dependencies/integration: Standard kernel `obj-$(CONFIG_...)` aggregation into one module/object.
- Risks/study notes: Only `device.o` gets the extra include path, implying local trace-header dependence is isolated there.
