## `sources/bpf-next/drivers/media/rc/ite-cir.c`
- Purpose: full PnP RC-core driver for ITE CIR hardware, covering receive, transmit, suspend/resume, IRQ handling, and per-chip register programming for IT8704/8713/8708/8709 variants.
- Important symbols: module params `sample_period` and `model_number`; generic helpers `ite_decode_bytes()`, `ite_set_carrier_params()`, `ite_tx_ir()`, `ite_cir_isr()`; per-variant ops tables in `ite_dev_descs[]`; PnP entrypoints `ite_probe/remove/suspend/resume/shutdown`.
- Dependencies/integration: depends on Linux PnP, port I/O (`inb/outb`), IRQs, waitqueues, spinlocks, and `rc-core`; binds PnP IDs in `ite_ids[]`, allocates/registers `struct rc_dev`, and exposes raw IR RX plus TX through RC-core callbacks.
- Risks/study notes: TX path mixes locking, waitqueues, and interrupt-driven FIFO refill; `last_idx &= (ITE_TX_FIFO_LEN);` looks suspicious because ring wrap usually masks with `LEN - 1`; several model descriptors set `.disable_rx = it87_idle_rx`/similar instead of the stronger disable helper, so compare intended semantics carefully; IT8709 access is explicitly racy around SRAM FIFO reset and uses reverse-engineered bridge protocol.

## `sources/bpf-next/drivers/media/rc/ite-cir.h`
- Purpose: shared ABI/header for the ITE CIR driver, defining device state, per-model ops, timing/carrier constants, FIFO sizes, and large register/bitfield maps for IT87/IT85/IT8708/IT8709 hardware.
- Important symbols: `struct ite_dev_params`, `struct ite_dev`, carrier limits (`ITE_LCF_*`, `ITE_HCF_*`), conversion macro `ITE_BITS_TO_US`, TX encoding constants (`ITE_TX_*`), and all register offsets/bit masks used by `ite-cir.c`.
- Dependencies/integration: consumed directly by `ite-cir.c`; its register definitions are the contract between generic RC-core logic and chip-specific low-level code.
- Risks/study notes: comments show some ambiguity from incomplete vendor docs and reverse engineering, especially for IT8708/IT8709; a field comment says “tx high carrier frequency” for `rx_high_carrier_freq`, which is documentation noise worth ignoring when reading logic.

## `sources/bpf-next/drivers/media/rc/keymaps/Kconfig`
- Purpose: Kconfig gate for building remote-controller keymap modules.
- Important symbols: `config RC_MAP`, `depends on RC_CORE`, `default y`.
- Dependencies/integration: enables the many `drivers/media/rc/keymaps/*.o` modules listed in the directory Makefile; help text also points to userspace `ir-keytable`/`v4l-utils` as an alternative source of maps.
- Risks/study notes: this is build plumbing only; the only policy choice is whether maps are built into the kernel/module tree versus loaded from userspace.

## `sources/bpf-next/drivers/media/rc/keymaps/Makefile`
- Purpose: build manifest for the RC keymap modules.
- Important symbols: `obj-$(CONFIG_RC_MAP) += ...` list, sorted alphabetically by file stem.
- Dependencies/integration: ties `CONFIG_RC_MAP` to compilation of all named map objects; this file is the integration point that makes each keymap selectable/buildable.
- Risks/study notes: order is maintenance-significant only for readability; missing entries orphan a keymap source, and comments explicitly require alphabetical sorting.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-adstech-dvb-t-pci.c`
- Purpose: registers the ADS Tech Instant TV DVB-T PCI keymap.
- Important symbols: `adstech_dvb_t_pci[]`, `adstech_dvb_t_pci_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_ADSTECH_DVB_T_PCI`, module init/exit wrappers.
- Dependencies/integration: standard `rc-map.h` pattern; consumers select this map name from RC-core-capable drivers/userspace.
- Risks/study notes: legacy `RC_PROTO_UNKNOWN` means the decoder side is external to this file; correctness risk is entirely scancode-to-key assignment quality.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-alink-dtu-m.c`
- Purpose: keymap module for the A-Link DTU(m) slim remote.
- Important symbols: `alink_dtu_m[]`, `alink_dtu_m_map`, `RC_PROTO_NEC`, `RC_MAP_ALINK_DTU_M`.
- Dependencies/integration: standard RC-core map registration; intended for NEC-decoded scancodes.
- Risks/study notes: compact table with no special handling; only visible nuance is vendor-specific semantic labeling such as `KEY_NEW` for a PIP-marked button.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-anysee.c`
- Purpose: Anysee remote keymap.
- Important symbols: `anysee[]`, `anysee_map`, `RC_PROTO_NEC`, `RC_MAP_ANYSEE`.
- Dependencies/integration: standard `rc_map_register()` module; uses NEC protocol and symbolic `KEY_FN` for F1/F2 buttons.
- Risks/study notes: multiple function-like buttons share generic Linux keycodes (`KEY_FN`, `KEY_VIDEO`, `KEY_SCREEN`), so userspace meaning depends on higher layers.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-apac-viewcomp.c`
- Purpose: keymap for the apac_viewcomp remote.
- Important symbols: `apac_viewcomp[]`, `apac_viewcomp_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_APAC_VIEWCOMP`.
- Dependencies/integration: classic map-only module registered with RC-core.
- Risks/study notes: comments expose label ambiguities (`vol up`/`vol down`, `chn up`/`chn down`) but the code is internally consistent; protocol remains legacy/unspecified.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-astrometa-t2hybrid.c`
- Purpose: Astrometa T2hybrid NEC keymap.
- Important symbols: `t2hybrid[]`, `t2hybrid_map`, `RC_PROTO_NEC`, `RC_MAP_ASTROMETA_T2HYBRID`.
- Dependencies/integration: standard keymap registration for RC-core.
- Risks/study notes: very small map; no menu/navigation layer beyond volume/channel/digits, so device support likely depends on limited hardware buttons.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-asus-pc39.c`
- Purpose: keymap for Asus PC-39 remotes bundled with certain Asus capture cards.
- Important symbols: `asus_pc39[]`, `asus_pc39_map`, `RC_PROTO_RC5`, `RC_MAP_ASUS_PC39`.
- Dependencies/integration: RC5 scancode table for RC-core.
- Risks/study notes: comments describe alternate button labels; several multimedia functions are mapped onto generic keys like `KEY_HOME`, `KEY_PVR`, `KEY_DVD`, which matters when tracing userspace behavior.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-asus-ps3-100.c`
- Purpose: keymap for the Asus My Cinema PS3-100 remote.
- Important symbols: `asus_ps3_100[]`, `asus_ps3_100_map`, `RC_PROTO_RC5`, `RC_MAP_ASUS_PS3_100`.
- Dependencies/integration: standard RC-core registration module.
- Risks/study notes: formatting is sloppy but syntactically straightforward; button semantics reuse many of the PC-39 codes, so this is effectively a variant-specific RC5 map.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-ati-tv-wonder-hd-600.c`
- Purpose: ADS/ATI TV Wonder HD 600 keymap.
- Important symbols: `ati_tv_wonder_hd_600[]`, `ati_tv_wonder_hd_600_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_ATI_TV_WONDER_HD_600`.
- Dependencies/integration: RC-core keymap module for legacy-type IR.
- Risks/study notes: regular grid-style mapping from remote rows; no unusual issues beyond legacy protocol tagging.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-ati-x10.c`
- Purpose: keymap for ATI X10 RF remotes, including intended button meanings from vendor docs.
- Important symbols: `ati_x10[]`, `ati_x10_map`, `RC_PROTO_OTHER`, `RC_MAP_ATI_X10`.
- Dependencies/integration: map-only module for non-IR/other-protocol scancodes passed through RC-core.
- Risks/study notes: comments explicitly discuss X11 keycode constraints and semantic compromises, so this file is partly policy, not just transcription; several keys A-F are treated as user-programmable.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-a16d.c`
- Purpose: Avermedia A16D keymap.
- Important symbols: `avermedia_a16d[]`, `avermedia_a16d_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERMEDIA_A16D`.
- Dependencies/integration: standard RC-core map module.
- Risks/study notes: contains duplicated media-style semantics (`KEY_REWIND` appears twice in intent terms, one entry near digits and one transport section), so read labels, not assumptions, when debugging.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-cardbus.c`
- Purpose: keymap for Avermedia CardBus remotes.
- Important symbols: `avermedia_cardbus[]`, `avermedia_cardbus_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERMEDIA_CARDBUS`.
- Dependencies/integration: RC-core registration only.
- Risks/study notes: dense table with many UI/media functions; it uses uncommon codes like `KEY_ANGLE`, `KEY_SAVE`, `KEY_DOT`, which may matter for application bindings.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-dvbt.c`
- Purpose: keymap for Avermedia DVB-T remotes.
- Important symbols: `avermedia_dvbt[]`, `avermedia_dvbt_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERMEDIA_DVBT`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: comments show some buttons double as arrows and digits on the physical remote; this file chooses one Linux keycode per scancode, so alternate physical meanings are collapsed.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-m135a.c`
- Purpose: combined keymap for Avermedia M135A boards shipping with two different remote models, RM-JX and RM-K6.
- Important symbols: `avermedia_m135a[]`, `avermedia_m135a_map`, `RC_PROTO_NEC`, `RC_MAP_AVERMEDIA_M135A`; comments split entries by remote type.
- Dependencies/integration: one RC-core map intentionally aggregates multiple NEC scancode sets for a single device family.
- Risks/study notes: mixed-variant tables can hide accidental overlaps and make provenance harder to trace; useful study point for how kernel keymaps sometimes unify hardware bundles rather than one-remote-per-file.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-m733a-rm-k6.c`
- Purpose: RM-K6-specific keymap for Avermedia M733A.
- Important symbols: `avermedia_m733a_rm_k6[]`, `avermedia_m733a_rm_k6_map`, `RC_PROTO_NEC`, `RC_MAP_AVERMEDIA_M733A_RM_K6`.
- Dependencies/integration: standard RC-core map registration.
- Risks/study notes: entries substantially mirror the RM-K6 subset in `rc-avermedia-m135a.c`; maintenance duplication is the main visible risk.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-rm-ks.c`
- Purpose: keymap for AverMedia RM-KS remotes.
- Important symbols: `avermedia_rm_ks[]`, `avermedia_rm_ks_map`, `RC_PROTO_NEC`, `RC_MAP_AVERMEDIA_RM_KS`.
- Dependencies/integration: normal keymap module for RC-core.
- Risks/study notes: compact, corrected table with provenance comments; no structural issues beyond standard mapping accuracy.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia.c`
- Purpose: generic Avermedia remote keymap.
- Important symbols: `avermedia[]`, `avermedia_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERMEDIA`.
- Dependencies/integration: standard map registration.
- Risks/study notes: several keys are mapped to application-oriented functions like `KEY_PRINT`, `KEY_CAMERA`, `KEY_SEARCH`; behavior depends strongly on userspace interpretation.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avertv-303.c`
- Purpose: keymap for AVERTV STUDIO 303 remotes.
- Important symbols: `avertv_303[]`, `avertv_303_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERTV_303`.
- Dependencies/integration: standalone RC-core keymap module.
- Risks/study notes: simple legacy map; note the use of letter-color keys and directional keys without OK/enter mapping.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-azurewave-ad-tu700.c`
- Purpose: NEC keymap for the TwinHan/AzureWave AD-TU700 remote.
- Important symbols: `azurewave_ad_tu700[]`, `azurewave_ad_tu700_map`, `RC_PROTO_NEC`, `RC_MAP_AZUREWAVE_AD_TU700`.
- Dependencies/integration: RC-core keymap module.
- Risks/study notes: richer modern STB-style map including zoom, subtitle, PIP, SAP, favorites; comments are important because many Linux keycodes are generic approximations.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-beelink-gs1.c`
- Purpose: Beelink GS1 NEC keymap.
- Important symbols: `beelink_gs1_table[]`, `beelink_gs1_map`, `RC_PROTO_NEC`, `RC_MAP_BEELINK_GS1`.
- Dependencies/integration: standard RC-core module.
- Risks/study notes: TV learn-mode keys are intentionally commented out, so this map only exposes the Android box side; helpful when studying what the kernel chooses not to model.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-beelink-mxiii.c`
- Purpose: Beelink Mini MXIII keymap.
- Important symbols: `beelink_mxiii[]`, `beelink_mxiii_map`, `RC_PROTO_NEC`, `RC_MAP_BEELINK_MXIII`.
- Dependencies/integration: small RC-core map.
- Risks/study notes: minimal navigation/volume-only remote; author email string in `MODULE_AUTHOR` is missing a closing `>`, which is metadata sloppiness, not logic.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-behold-columbus.c`
- Purpose: BeholdTV Columbus remote keymap, with comments preserving physical layout.
- Important symbols: `behold_columbus[]`, `behold_columbus_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_BEHOLD_COLUMBUS`.
- Dependencies/integration: standard RC-core map registration.
- Risks/study notes: ascii-art comments are the main study aid here; they show how maintainers justify semantic assignments from unlabeled/ambiguous hardware.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-behold.c`
- Purpose: keymap for BeholdTV 60x/M6 series remotes using NECX-style full codes.
- Important symbols: `behold[]`, `behold_map`, `RC_PROTO_NECX`, `RC_MAP_BEHOLD`.
- Dependencies/integration: RC-core map with full extended scancodes, not just low-byte data.
- Risks/study notes: comments flag several questionable assignments (`XXX`), so this table should be read as best-effort, not authoritative hardware truth.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-budget-ci-old.c`
- Purpose: legacy “middle of the road” keymap spanning multiple similar remotes.
- Important symbols: `budget_ci_old[]`, `budget_ci_old_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_BUDGET_CI_OLD`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: comments explicitly admit compromises between Zenith and Hauppauge variants, so one visible risk is behavioral mismatch for some bundled remotes.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-cec.c`
- Purpose: built-in CEC remote keymap mapping HDMI CEC user-control codes to Linux input keycodes.
- Important symbols: `cec[]`, exported `cec_map`, `RC_PROTO_CEC`, `RC_MAP_CEC`; no `module_init/module_exit`.
- Dependencies/integration: special-case integration into `rc-core`/CEC code, described in comments as intentionally not loadable on demand due to async context restrictions.
- Risks/study notes: some CEC opcodes needing extra parameters are intentionally not mapped to keys; also, extended “play function” subcodes are encoded as composite integers like `0x6005`, which is a notable ABI detail.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-cinergy-1400.c`
- Purpose: keymap for Cinergy 1400 DVB-T remotes.
- Important symbols: `cinergy_1400[]`, `cinergy_1400_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_CINERGY_1400`.
- Dependencies/integration: standard RC-core keymap module.
- Risks/study notes: compact table with distinct media tail (`0x40`+ codes); nothing unusual beyond legacy protocol labeling.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-cinergy.c`
- Purpose: generic Cinergy remote keymap.
- Important symbols: `cinergy[]`, `cinergy_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_CINERGY`.
- Dependencies/integration: RC-core map registration.
- Risks/study notes: includes mouse-like buttons `BTN_LEFT`/`BTN_RIGHT`, so this map is not purely keyboard/media oriented and may affect consumers assuming only `KEY_*` events.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-ct-90405.c`
- Purpose: NEC keymap for Toshiba CT-90405 remotes.
- Important symbols: `ct_90405[]`, `ct_90405_map`, `RC_PROTO_NEC`, `RC_MAP_CT_90405`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: includes a few long scancodes like `0x40be43`, implying extended NEC variants or prefix handling by the decoder; good file to study mixed-width NEC map entries.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-d680-dmb.c`
- Purpose: keymap imported from `cxusb.c` for D680 DMB remotes.
- Important symbols: `rc_map_d680_dmb_table[]`, `d680_dmb_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_D680_DMB`.
- Dependencies/integration: RC-core module using legacy protocol classification.
- Risks/study notes: several buttons are deliberately `KEY_UNKNOWN`, making this a partial map by design; useful when tracing unmapped hardware buttons.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-delock-61959.c`
- Purpose: NECX keymap for Delock 61959 remotes.
- Important symbols: `delock_61959[]`, `delock_61959_map`, `RC_PROTO_NECX`, `RC_MAP_DELOCK_61959`.
- Dependencies/integration: standard RC-core map registration.
- Risks/study notes: small, focused map with both `KEY_POWER` and `KEY_POWER2`; userspace needs to distinguish soft power versus alternate power semantics if it cares.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dib0700-nec.c`
- Purpose: large NEC keymap merged from multiple dib0700-based devices.
- Important symbols: `dib0700_nec_table[]`, `dib0700_nec_map`, `RC_PROTO_NEC`, `RC_MAP_DIB0700_NEC_TABLE`.
- Dependencies/integration: single RC-core keymap serving Pixelview, EvolutePC, and Elgato variants.
- Risks/study notes: comments explicitly call the table “a real mess”; mixed-device aggregation is the core maintenance risk and makes provenance/debugging harder.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dib0700-rc5.c`
- Purpose: large RC5 keymap merged from multiple dib0700-device remotes.
- Important symbols: `dib0700_rc5_table[]`, `dib0700_rc5_map`, `RC_PROTO_RC5`, `RC_MAP_DIB0700_RC5_TABLE`.
- Dependencies/integration: one module covers Pinnacle, Terratec, Hauppauge, Leadtek, and Nova-TD remotes.
- Risks/study notes: same “real mess” comment as the NEC companion file; this is a study case in historical accumulation rather than clean per-device separation.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-digitalnow-tinytwin.c`
- Purpose: NEC keymap for the DigitalNow TinyTwin remote.
- Important symbols: `digitalnow_tinytwin[]`, `digitalnow_tinytwin_map`, `RC_PROTO_NEC`, `RC_MAP_DIGITALNOW_TINYTWIN`.
- Dependencies/integration: standard RC-core keymap.
- Risks/study notes: mixes TV-side and PC-side power buttons plus colored media-launch keys; comments are important for interpreting symbolic icons.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-digittrade.c`
- Purpose: NEC keymap for Digittrade DVB-T USB Stick remotes.
- Important symbols: `digittrade[]`, `digittrade_map`, `RC_PROTO_NEC`, `RC_MAP_DIGITTRADE`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: straightforward table imported from another header; visible concern is only that several labels like “TIMESHIFT” are mapped to generalized Linux keys (`KEY_PLAYPAUSE`).

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dm1105-nec.c`
- Purpose: remote keymap for DVBWorld/DM1105 devices.
- Important symbols: `dm1105_nec[]`, `dm1105_nec_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_DM1105_NEC`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: despite the filename, `rc_proto` is `RC_PROTO_UNKNOWN`; also `KEY_RECORD` is used for both “rec” and “cap”, so distinct physical meanings collapse.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dntv-live-dvb-t.c`
- Purpose: keymap for the DigitalNow DNTV Live DVB-T remote.
- Important symbols: `dntv_live_dvb_t[]`, `dntv_live_dvb_t_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_DNTV_LIVE_DVB_T`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: classic compact legacy map with no navigation arrows; semantics lean toward TV/capture software rather than generic desktop use.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dntv-live-dvbt-pro.c`
- Purpose: keymap for the DigitalNow DNTV Live DVB-T Pro remote.
- Important symbols: `dntv_live_dvbt_pro[]`, `dntv_live_dvbt_pro_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_DNTV_LIVE_DVBT_PRO`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: much richer than the non-Pro version, with many STB/media keys; still tagged as legacy/unknown protocol, so the actual decoder choice lives elsewhere.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dreambox.c`
- Purpose: NEC keymap covering two Dreambox remote families: RC10/RC0/RCU-BT and RC20/RC-BT.
- Important symbols: `dreambox[]`, `dreambox_map`, `RC_PROTO_NEC`, `RC_MAP_DREAMBOX`.
- Dependencies/integration: one map aggregates two address spaces (`0x32xx` and `0x34xx`) under RC-core.
- Risks/study notes: comments mark buttons that are not IR-addressable, so this map intentionally models only the IR-visible subset of hybrid IR/BT remotes.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dtt200u.c`
- Purpose: NEC keymap for the Wideview WT-220U/tiny Yakumo-style remote.
- Important symbols: `dtt200u_table[]`, `dtt200u_map`, `RC_PROTO_NEC`, `RC_MAP_DTT200U`.
- Dependencies/integration: standard map registration.
- Risks/study notes: very small table with few buttons; useful as an example of minimalist remote support.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dvbsky.c`
- Purpose: RC5 keymap for DVBSky remotes, using full RC5 codes.
- Important symbols: `rc5_dvbsky[]`, `rc5_dvbsky_map`, `RC_PROTO_RC5`, `RC_MAP_DVBSKY`.
- Dependencies/integration: standard RC-core module.
- Risks/study notes: comment notes the table contains complete RC5 codes, not just data bits; that matters if comparing against sources that show only command values.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dvico-mce.c`
- Purpose: NEC keymap for DViCO MCE-style remotes imported from `cxusb.c`.
- Important symbols: `rc_map_dvico_mce_table[]`, `dvico_mce_map`, `RC_PROTO_NEC`, `RC_MAP_DVICO_MCE`.
- Dependencies/integration: RC-core keymap module.
- Risks/study notes: includes both `KEY_POWER2` and `KEY_POWER`, plus Windows/start-style keys, showing typical media-center remote dual semantics.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dvico-portable.c`
- Purpose: NEC keymap for DViCO portable remotes.
- Important symbols: `rc_map_dvico_portable_table[]`, `dvico_portable_map`, `RC_PROTO_NEC`, `RC_MAP_DVICO_PORTABLE`.
- Dependencies/integration: standard RC-core module.
- Risks/study notes: contains explicit `KEY_UNKNOWN` entries (`INPUT`, `HD`), so some hardware functions remain intentionally unresolved.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-em-terratec.c`
- Purpose: Terratec remote keymap.
- Important symbols: `em_terratec[]`, `em_terratec_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_EM_TERRATEC`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: includes `KEY_PRINT` and `KEY_BACKSPACE`, reflecting application-specific bindings rather than pure STB semantics.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-encore-enltv-fm53.c`
- Purpose: keymap for Encore ENLTV-FM v5.3 remotes.
- Important symbols: `encore_enltv_fm53[]`, `encore_enltv_fm53_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_ENCORE_ENLTV_FM53`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: multiple directional/media meanings are overloaded onto single Linux keys via comments; interpretation depends on the attached application.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-encore-enltv.c`
- Purpose: keymap for black/white Encore ENLTV-FM remotes.
- Important symbols: `encore_enltv[]`, `encore_enltv_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_ENCORE_ENLTV`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: comments note the physical power button “does nothing” despite sending data, a useful hardware quirk; several DVD-mode and TV-mode meanings are multiplexed into one table.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-encore-enltv2.c`
- Purpose: keymap for silver Encore ENLTV2-FM remotes.
- Important symbols: `encore_enltv2[]`, `encore_enltv2_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_ENCORE_ENLTV2`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: classic analog-TV-card layout with PIP/timeshift/camera keys; no structural complexity beyond mapping correctness.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-evga-indtube.c`
- Purpose: keymap for EVGA inDtube remotes.
- Important symbols: `evga_indtube[]`, `evga_indtube_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_EVGA_INDTUBE`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: very small transport-oriented map; limited button count means much of device behavior must come from other UI layers.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-eztv.c`
- Purpose: keymap for EZTV remotes with multiple operating modes.
- Important symbols: `eztv[]`, `eztv_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_EZTV`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: comments repeatedly show one physical key changing meaning across DVR/DVD/music modes, but the kernel exposes only one Linux keycode per scancode.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-flydvb.c`
- Purpose: keymap for FlyDVB remotes.
- Important symbols: `flydvb[]`, `flydvb_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_FLYDVB`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: transport/PIP/source mappings are conventional; `KEY_ANGLE` for an unlabeled swap key is a semantic compromise worth noting.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-flyvideo.c`
- Purpose: keymap for FlyVideo remotes.
- Important symbols: `flyvideo[]`, `flyvideo_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_FLYVIDEO`.
- Dependencies/integration: RC-core registration module.
- Risks/study notes: the unlabeled `0x0a` key is mapped to `KEY_ANGLE` with a comment that it “may be used as the PAUSE button”, so this table has at least one uncertain assignment.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-fusionhdtv-mce.c`
- Purpose: DViCO Fusion HDTV MCE keymap.
- Important symbols: `fusionhdtv_mce[]`, `fusionhdtv_mce_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_FUSIONHDTV_MCE`.
- Dependencies/integration: standard RC-core map module.
- Risks/study notes: strong Windows Media Center semantics (`KEY_CYCLEWINDOWS`, start/logo button); good study case for media-center-era remote mappings.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-gadmei-rm008z.c`
- Purpose: keymap for GADMEI RM008Z remotes.
- Important symbols: `gadmei_rm008z[]`, `gadmei_rm008z_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_GADMEI_RM008Z`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: uses `KEY_TAB` as a “back” key and `KEY_ZOOM` for fullscreen, showing typical reuse of generic keycodes where no exact Linux semantic exists.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-geekbox.c`
- Purpose: NEC keymap for the GeekBox remote.
- Important symbols: `geekbox[]`, `geekbox_map`, `RC_PROTO_NEC`, `RC_MAP_GEEKBOX`.
- Dependencies/integration: small Android-box-style RC-core map.
- Risks/study notes: minimal navigation/home/menu/power set; good contrast with older TV-tuner remotes that carried many more media/application keys.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-genius-tvgo-a11mce.c`
- Purpose: keymap for the Genius TVGO A11MCE remote.
- Important symbols: `genius_tvgo_a11mce[]`, `genius_tvgo_a11mce_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_GENIUS_TVGO_A11MCE`.
- Dependencies/integration: standard RC-core map module.
- Risks/study notes: several buttons have dual labels and nonstandard placement; the comments are essential to understand why navigation/media keys are assigned as they are.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-gotview7135.c`
- Purpose: keymap for GotView 7135 remotes.
- Important symbols: `gotview7135[]`, `gotview7135_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_GOTVIEW7135`.
- Dependencies/integration: RC-core map registration.
- Risks/study notes: includes unusual `KEY_F21`-`KEY_F24` assignments for timeshift modes, so userspace must know these function-key bindings or remap them.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-hauppauge.c`
- Purpose: very large RC5 keymap covering many Hauppauge remotes across several generations and address spaces.
- Important symbols: `rc5_hauppauge_new[]`, `rc5_hauppauge_new_map`, `RC_PROTO_RC5`, `RC_MAP_HAUPPAUGE`; comments segment the table by remote family (`0x1e`, `0x1f`, `0x1d`, `0x1c`, `0x00`, `0x19`).
- Dependencies/integration: one RC-core map intentionally aggregates gray, old gray, black, MiniStick, HVR-930C, and credit-card remotes.
- Risks/study notes: aggregation is the main maintenance burden, but comments are unusually good; this file is a useful reference for how RC5 address bits are preserved in Linux keymaps.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-hisi-poplar.c`
- Purpose: NEC keymap for the HiSilicon Poplar board remote.
- Important symbols: `hisi_poplar_keymap[]`, `hisi_poplar_map`, `RC_PROTO_NEC`, `RC_MAP_HISI_POPLAR`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: `0x0000b2c5` is assigned twice (`KEY_DELETE` and `KEY_BACK`), so later lookup behavior depends on RC-core table handling; this duplication is the main visible correctness risk.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-hisi-tv-demo.c`
- Purpose: NEC keymap for a HiSilicon TV demo board remote.
- Important symbols: `hisi_tv_demo_keymap[]`, `hisi_tv_demo_map`, `RC_PROTO_NEC`, `RC_MAP_HISI_TV_DEMO`.
- Dependencies/integration: standard map registration.
- Risks/study notes: includes `BTN_1`/`BTN_2`, unusual in remote maps; indicates some remote controls are treated partly like generic buttons rather than strictly media keys.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-imon-mce.c`
- Purpose: RC6 MCE keymap for iMON/Antec Veris hardware-decoded Windows Media Center remotes.
- Important symbols: `imon_mce[]`, `imon_mce_map`, `RC_PROTO_RC6_MCE`, `RC_MAP_IMON_MCE`.
- Dependencies/integration: depends on hardware already decoding RC6 into scancodes; RC-core only performs map lookup.
- Risks/study notes: many duplicate semantic entries exist because different receivers decode the same physical buttons differently; comments call this out explicitly.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-imon-pad.c`
- Purpose: iMON PAD / Antec Veris RM-200 keymap using `RC_PROTO_IMON`.
- Important symbols: `imon_pad[]`, `imon_pad_map`, `RC_PROTO_IMON`, `RC_MAP_IMON_PAD`.
- Dependencies/integration: RC-core map for SoundGraph-specific protocol values, including mouse buttons and keyboard-like scancodes.
- Risks/study notes: heavy duplication across receiver variants is intentional; this is a mixed remote-and-pointer map, not a pure media key table.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-imon-rsc.c`
- Purpose: NECX keymap for iMON RSC remotes.
- Important symbols: `imon_rsc[]`, `imon_rsc_map`, `RC_PROTO_NECX`, `RC_MAP_IMON_RSC`.
- Dependencies/integration: RC-core keymap; comments note the directional “stick” uses its own protocol and is handled elsewhere by a BPF decoder.
- Risks/study notes: this file deliberately excludes stick-direction decoding beyond regular buttons, so full remote behavior is split across kernel/userspace components.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-iodata-bctv7e.c`
- Purpose: IO-DATA BCTV7E keymap.
- Important symbols: `iodata_bctv7e[]`, `iodata_bctv7e_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_IODATA_BCTV7E`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: unusual symbolic keys like `KEY_L`, `KEY_M`, `KEY_VCR` reflect tuner-app semantics rather than generic desktop/media conventions.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-it913x-v1.c`
- Purpose: combined NECX keymap for “ITE Generic remotes Version 1”, covering at least two remote types.
- Important symbols: `it913x_v1_rc[]`, `it913x_v1_map`, `RC_PROTO_NECX`, `RC_MAP_IT913X_V1`.
- Dependencies/integration: RC-core keymap aggregating full extended NECX scancodes for multiple form factors.
- Risks/study notes: mixed remote types in one table increase overlap/debug risk; comments clearly delimit “Type 1” and “Type 2”, which matters when tracing a specific handset.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-it913x-v2.c`
- Purpose: combined NECX keymap for “ITE Generic remotes Version 2”, again covering multiple remote types.
- Important symbols: `it913x_v2_rc[]`, `it913x_v2_map`, `RC_PROTO_NECX`, `RC_MAP_IT913X_V2`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: one scancode `0x866b18` is assigned both `KEY_VOLUMEDOWN` and `KEY_CHANNELDOWN`, a visible conflict; several comments also admit unassigned or approximate button semantics.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-kaiomy.c`
- Purpose: keymap for the Kaiomy TVnPC U2 remote.
- Important symbols: `kaiomy[]`, `kaiomy_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_KAIOMY`.
- Dependencies/integration: standard RC-core map module.
- Risks/study notes: clean, symmetric tuner-style layout with navigation and color buttons; little visible risk beyond ordinary mapping correctness.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-khadas.c`
- Purpose: NEC keymap for Khadas VIM/EDGE SBC remotes.
- Important symbols: `khadas[]`, `khadas_map`, `RC_PROTO_NEC`, `RC_MAP_KHADAS`.
- Dependencies/integration: small Android/SBC-oriented RC-core map.
- Risks/study notes: `KEY_MUTE` is commented as mouse, meaning Linux semantic is only approximate; otherwise minimal and straightforward.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-khamsin.c`
- Purpose: NECX keymap for the KHAMSIN IR/BT remote’s IR mode.
- Important symbols: `khamsin[]`, `khamsin_map`, `RC_PROTO_NECX`, `RC_MAP_KHAMSIN`.
- Dependencies/integration: RC-core only models IR-visible controls; comments explain the remote also has BT/STB mode.
- Risks/study notes: scope is intentionally partial because the remote is dual-mode; useful when studying how Linux splits IR and BT handling paths.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-kworld-315u.c`
- Purpose: NEC keymap for Kworld 315U remotes.
- Important symbols: `kworld_315u[]`, `kworld_315u_map`, `RC_PROTO_NEC`, `RC_MAP_KWORLD_315U`.
- Dependencies/integration: standard RC-core module.
- Risks/study notes: later files/comments state similar remotes exist with extra NEC address bytes, so this file is a useful baseline for comparison with IT913x/MSI variants.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-kworld-pc150u.c`
- Purpose: keymap for Kworld PC150-U remotes.
- Important symbols: `kworld_pc150u[]`, `kworld_pc150u_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_KWORLD_PC150U`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: includes desktop-oriented keys like `KEY_EMAIL`, `KEY_SYSRQ`, `KEY_SOUND`, and color keys repurposed as A/B/C, so user-facing behavior may be application-specific.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-kworld-plus-tv-analog.c`
- Purpose: keymap for Kworld Plus TV Analog Lite PCI remotes.
- Important symbols: `kworld_plus_tv_analog[]`, `kworld_plus_tv_analog_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_KWORLD_PLUS_TV_ANALOG`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: comments explicitly describe duplicate/conflicting scancodes between number keys and directional buttons, and the file intentionally omits some mappings because the original disambiguation mechanism is unknown.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-leadtek-y04g0051.c`
- Purpose: NEC keymap for LeadTek Y04G0051 remotes.
- Important symbols: `leadtek_y04g0051[]`, `leadtek_y04g0051_map`, `RC_PROTO_NEC`, `RC_MAP_LEADTEK_Y04G0051`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: table contains duplicate-intent buttons (`KEY_OK` and `KEY_VIDEO` each appear twice for two physical buttons), which is fine but worth noting when testing UI flows.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-lme2510.c`
- Purpose: NEC keymap covering three LME2510 remote types in one module.
- Important symbols: `lme2510_rc[]`, `lme2510_map`, `RC_PROTO_NEC`, `RC_MAP_LME2510`; comments split Type 1/2/3.
- Dependencies/integration: aggregated RC-core keymap for multiple bundled remotes.
- Risks/study notes: one visible oddity is duplicate `KEY_PAUSE` semantics in Type 1 (`0xef12f906` and `0xef12fd02`); as with other merged tables, variant separation is logical, not structural.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-manli.c`
- Purpose: keymap for MANLI/BeholdTV-family remotes, with physical layout comments.
- Important symbols: `manli[]`, `manli_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_MANLI`.
- Dependencies/integration: standard RC-core map module.
- Risks/study notes: many comments are marked `XXX`, so several semantic assignments are admitted guesses rather than confirmed labels.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-mecool-kii-pro.c`
- Purpose: NEC keymap for the Mecool Kii Pro remote.
- Important symbols: `mecool_kii_pro[]`, `mecool_kii_pro_map`, `RC_PROTO_NEC`, `RC_MAP_MECOOL_KII_PRO`.
- Dependencies/integration: Android/STB-style RC-core map.
- Risks/study notes: includes app/mouse/web/function mappings via generic Linux keys like `KEY_APPSELECT`, `KEY_CONTEXT_MENU`, `KEY_WWW`; userspace interpretation is platform-specific.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-mecool-kiii-pro.c`
- Purpose: NEC keymap for the Mecool Kiii Pro remote.
- Important symbols: `mecool_kiii_pro[]`, `mecool_kiii_pro_map`, `RC_PROTO_NEC`, `RC_MAP_MECOOL_KIII_PRO`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: closely related to the Kii Pro map but not identical; keeping separate files avoids address/semantics drift between near-clone remotes.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10-digitainer.c`
- Purpose: RF keymap for a Medion X10 Digitainer variant with a scrollwheel.
- Important symbols: `medion_x10_digitainer[]`, `medion_x10_digitainer_map`, `RC_PROTO_OTHER`, `RC_MAP_MEDION_X10_DIGITAINER`.
- Dependencies/integration: RC-core map for non-IR/X10 RF scancodes.
- Risks/study notes: scrollwheel notches are compressed to one-step key events with comments documenting the range; file also includes fallback mappings for buttons absent on this remote but present on related X10 variants.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10-or2x.c`
- Purpose: RF keymap for Medion X10 OR22/OR24 remotes with an MCE button.
- Important symbols: `medion_x10_or2x[]`, `medion_x10_or2x_map`, `RC_PROTO_OTHER`, `RC_MAP_MEDION_X10_OR2X`.
- Dependencies/integration: RC-core registration for X10 RF remotes.
- Risks/study notes: more media-center-oriented than the older X10 map; uses `KEY_MEDIA` for the Windows MCE button, which is a policy choice worth remembering.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10.c`
- Purpose: baseline Medion X10 RF remote keymap.
- Important symbols: `medion_x10[]`, `medion_x10_map`, `RC_PROTO_OTHER`, `RC_MAP_MEDION_X10`.
- Dependencies/integration: RC-core map module for X10 RF devices.
- Risks/study notes: strongly PC/media-app oriented key assignments (`KEY_DIRECTORY`, `KEY_KEYBOARD`, `KEY_EDIT`, `KEY_SWITCHVIDEOMODE`), so it behaves less like a set-top-box remote and more like an application controller.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-minix-neo.c`
- Purpose: NEC keymap for the Minix NEO remote.
- Important symbols: `minix_neo[]`, `minix_neo_map`, `RC_PROTO_NEC`, `RC_MAP_MINIX_NEO`.
- Dependencies/integration: small Android-box-style RC-core map.
- Risks/study notes: minimal button set centered on navigation, volume, home/menu/config; useful as a modern sparse remote example.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-msi-digivox-ii.c`
- Purpose: NEC keymap for the MSI DIGIVOX mini II remote.
- Important symbols: `msi_digivox_ii[]`, `msi_digivox_ii_map`, `RC_PROTO_NEC`, `RC_MAP_MSI_DIGIVOX_II`.
- Dependencies/integration: standard RC-core module.
- Risks/study notes: tiny numeric/navigation map with little metadata; no visible complexity.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-msi-digivox-iii.c`
- Purpose: NECX keymap for the MSI DIGIVOX mini III remote, noted as similar to Kworld 315U.
- Important symbols: `msi_digivox_iii[]`, `msi_digivox_iii_map`, `RC_PROTO_NECX`, `RC_MAP_MSI_DIGIVOX_III`.
- Dependencies/integration: RC-core map using extended NEC address bytes.
- Risks/study notes: comments explicitly explain why this is separate from `rc-kworld-315u.c`: same layout, different full scancode format.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-msi-tvanywhere-plus.c`
- Purpose: keymap for MSI TV@nywhere Plus remotes, with detailed layout notes.
- Important symbols: `msi_tvanywhere_plus[]`, `msi_tvanywhere_plus_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_MSI_TVANYWHERE_PLUS`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: comments describe duplicate button codes that differ only by an added `0x20` and may be indistinguishable in practice; this is the main behavioral caveat.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-msi-tvanywhere.c`
- Purpose: keymap for MSI TV@nywhere MASTER remotes.
- Important symbols: `msi_tvanywhere[]`, `msi_tvanywhere_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_MSI_TVANYWHERE`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: sparse table with nonstandard semantics like `KEY_FN`, `KEY_TIME`, `KEY_MEDIA`, `KEY_SLOW`; dependent software likely expects tuner-specific bindings.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-mygica-utv3.c`
- Purpose: RC5 keymap for the MyGica UTV3 analog USB TV box remote.
- Important symbols: `mygica_utv3[]`, `mygica_utv3_map`, `RC_PROTO_RC5`, `RC_MAP_MYGICA_UTV3`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: recent addition relative to many other files; concise and conventional, with explicit “single/double/triple digit” mapping via `KEY_DIGITS`.
