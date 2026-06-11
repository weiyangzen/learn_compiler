## `sources/bpf-next/drivers/media/rc/keymaps/rc-nebula.c`
Purpose: static keymap module for the Nebula remote, registering `RC_MAP_NEBULA` with `RC_PROTO_RC5`. Important symbols are the `nebula[]` scan table, `nebula_map`, and the `module_init/module_exit` registration hooks. Integration is minimal: rc-core consumes this map when a device selects the map name. Risk/study note: several vendor-specific buttons are mapped to generic `KEY_F13`..`KEY_F19`/keypad symbols, so userspace meaning depends on higher layers rather than kernel semantics.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-nec-terratec-cinergy-xs.c`
Purpose: NEC-protocol keymap for two Terratec Cinergy XS remote variants, both exposed under `RC_MAP_NEC_TERRATEC_CINERGY_XS`. The table mixes 16-bit-like codes (`0x14xx`) and extended codes (`0x04ebxx`) to cover grey/orange and black remotes in one map. Dependencies are only `rc-map.h`/module init registration. Risk: merging two physical remotes into one namespace is convenient, but overlapping semantics or future device-specific quirks would need driver-side discrimination rather than map-level changes.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-norwood.c`
Purpose: legacy keymap for Norwood Micro TV tuner remotes, registered as `RC_MAP_NORWOOD` with `RC_PROTO_UNKNOWN`. The table emphasizes multimedia and tuner controls plus some unusual assignments like `KEY_AGAIN`, `KEY_KPPLUS`, and `KEY_ZOOM`. Integration role is purely lookup-driven in rc-core. Risk: `RC_PROTO_UNKNOWN` means decode path depends on legacy/raw handling elsewhere, and comments show some keys are only best-effort semantic matches.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-npgtech.c`
Purpose: legacy keymap for an `npgtech` remote with many media-center style actions, exposed as `RC_MAP_NPGTECH`. Notable symbols are unusual mappings like `KEY_SWITCHVIDEOMODE`, `KEY_KEYBOARD`, `KEY_GOTO`, and `KEY_MACRO`, which preserve remote labeling more than standard TV semantics. Dependencies and lifecycle are the standard rc-map register/unregister pattern. Risk: several labels are inferred from comments rather than standard IR conventions, so userspace expectations may differ.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-odroid.c`
Purpose: compact NEC keymap for the HardKernel ODROID remote, registered as `RC_MAP_ODROID`. The table is small and oriented around Android/STB navigation: power, home, menu, back, mute, arrows, volume. Integration is straightforward and intended for boards using this bundled remote. Risk/study note: no numeric/media keys are provided, so this map is tightly scoped to UI navigation use cases.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pctv-sedna.c`
Purpose: legacy keymap for PCTV Sedna/Kozumi-style 28-key remotes, under `RC_MAP_PCTV_SEDNA`. The base mapping is extended by a few “additional codes for Kozumi's remote”, so one map intentionally spans close variants. Integration is standard rc-core registration. Risk: mixed-variant support can hide model-specific conflicts, but the file documents which entries are add-ons.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pine64.c`
Purpose: NECX keymap for the Pine64 IR remote, exported as `RC_MAP_PINE64`. Important details are Android/STB-oriented mappings (`KEY_WWW`, `KEY_HOME`, `KEY_BACK`, `KEY_EPG` for “mouse”) and use of 24-bit NECX-style scancodes. Integration is for Pine64-based receivers using rc-core decode. Risk: comments show some keys are repurposed (“mouse”), so semantic meaning is partly UI-specific rather than protocol-specific.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-color.c`
Purpose: legacy keymap for a Pinnacle “color” remote, using `RC_PROTO_UNKNOWN` and `RC_MAP_PINNACLE_COLOR`. The table covers colored teletext keys, navigation, transport controls, and digit entry, with a few PC-ish actions like `KEY_PRINT`. Integration is passive via rc-core map lookup. Risk: unknown protocol and old naming suggest this exists mainly for backward compatibility rather than modern normalized behavior.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-grey.c`
Purpose: legacy keymap for a Pinnacle “grey” remote, registered as `RC_MAP_PINNACLE_GREY`. Notable symbols include letter keys (`KEY_P`, `KEY_L`, `KEY_I`) and media/tuner controls, implying the hardware has branded nonstandard buttons. Dependencies are the standard keymap interfaces only. Risk: these letter-key mappings are intentionally literal, so application behavior depends on userspace binding them meaningfully.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pinnacle-pctv-hd.c`
Purpose: RC5 keymap for the Pinnacle PCTV HD 800i mini remote, exported as `RC_MAP_PINNACLE_PCTV_HD`. It maps a small “mini remote” layout with transport controls, volume/channel, digits, and a few labeled-symbol buttons (`KEY_ZOOM`, `KEY_SUBTITLE`, `KEY_HELP`). Integration role is especially relevant because other drivers can choose this map name for bundled remotes. Risk: button semantics are partly comment-driven (“Square”, “T”, “?”), so behavior is conservative but not deeply standardized.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-002t.c`
Purpose: NECX keymap for the Pixelview 002-T remote, registered as `RC_MAP_PIXELVIEW_002T`. It is a relatively small table centered on digits, channel/volume, directional controls, and record/snapshot/zoom. Integration is simple map registration. Risk/study note: this file uses `KEY_POWER2` rather than `KEY_POWER`, preserving remote intent but potentially differing from system power expectations.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-mk12.c`
Purpose: NECX keymap for the Pixelview MK-F12 / Ultra Pro remote, exposed as `RC_MAP_PIXELVIEW_MK12`. Important entries include TV/radio/source/timeshift-style controls and standard transport/navigation. Integration is the same static map pattern. Risk: symbolic choices like `KEY_DIGITS` for “+100” and `KEY_AGAIN` for “loop” are compatibility-minded rather than universally intuitive.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview-new.c`
Purpose: legacy keymap for a newer Pixelview remote used on PV MPEG 8000GT boards, under `RC_MAP_PIXELVIEW_NEW`. The table is similar to other Pixelview layouts but uses shorter scancodes and `RC_PROTO_UNKNOWN`, with time-shift, search, camera, and transport controls. Integration is for older drivers/boards that decode raw legacy frames. Risk: because protocol is unspecified here, correctness depends on receiver-side decoder setup outside this file.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pixelview.c`
Purpose: legacy Pixelview keymap registered as `RC_MAP_PIXELVIEW`. It mixes tuner/media controls, digits, transport-ish actions, fine-tune keys mapped to keypad plus/minus, and a few legacy application actions like `KEY_SETUP`, `KEY_GOTO`, `KEY_REFRESH`. Integration is purely via rc-core map naming. Risk: comments indicate some button labels invert expected semantics (“chn down/up”, “vol down/up”), so scancode-to-key choice is based on intended UI behavior, not necessarily textual labeling.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-powercolor-real-angel.c`
Purpose: legacy keymap for the Powercolor Real Angel 330 remote, exported as `RC_MAP_POWERCOLOR_REAL_ANGEL`. It covers TV-style controls plus app/media-specific functions like `KEY_MEDIA`, `KEY_SWITCHVIDEOMODE`, snapshot, autoscan, FM radio, and full-screen. Dependencies are minimal. Risk: several functions are application-centric, so on generic userspace stacks some keys may feel arbitrary without product-specific bindings.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-proteus-2309.c`
Purpose: legacy keymap for a Proteus 2309 remote, registered as `RC_MAP_PROTEUS_2309`. The table is sparse: digits plus a handful of power, zoom, backspace/recall, volume/channel, and a few generic or opaque keys like `KEY_S` and `KEY_F1`. Integration is standard rc-map registration. Risk: comments show weak certainty for some mappings, making this more of a compatibility artifact than a strongly modeled remote.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-purpletv.c`
Purpose: legacy keymap for the PurpleTV remote, under `RC_MAP_PURPLETV`. Important details are TV-centric mappings for digits, recall, volume/channel, zoom, source, MTS/language, autoscan, timeshift, and transport keys. Integration role is passive lookup in rc-core. Risk: a few transport comments include question marks (“Forward ?”, “Backward ?”), signaling uncertain historical mapping.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pv951.c`
Purpose: legacy keymap for the PV951 remote, registered as `RC_MAP_PV951`. It includes common TV controls plus a number of uncertain semantic matches noted in comments, such as duplicate `KEY_TV` assignments and unusual uses of `KEY_EQUAL`, `KEY_KPPLUS`, and `KEY_SOUND`. Integration is unchanged from other keymap-only modules. Risk: this map explicitly encodes uncertainty, so it should be treated as a best-effort compatibility table.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-rc6-mce.c`
Purpose: canonical RC6-MCE keymap for Windows Media Center/eHome remotes, exported as `RC_MAP_RC6_MCE` with `RC_PROTO_RC6_MCE`. This is a central integration asset: many receivers default to this map, and it includes broad media-center coverage, colored keys, application launch buttons, and TV-specific extras. Dependencies are only rc-core keymap interfaces, but the map is semantically important across multiple drivers. Risk/study note: some keys reflect OEM variants and historic repurposing (`KEY_SLEEP` formerly PC power, duplicate `KEY_PLAYPAUSE` entries), so downstream behavior must tolerate remote-family variation.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-real-audio-220-32-keys.c`
Purpose: legacy keymap for the Zogis Real Audio 220 32-key remote, registered as `RC_MAP_REAL_AUDIO_220_32_KEYS`. The layout emphasizes radio/source/stereo selection, prev/next/timeshift, record/play/pause, and standard numeric/channel/volume controls. Integration remains standard rc-map registration. Risk: `KEY_POWER2` rather than `KEY_POWER` and `KEY_AUDIO` for stereo mode are deliberate but product-specific semantics.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-reddo.c`
Purpose: NECX keymap for the Reddo remote, documented as derived from `rc-msi-digivox-iii` but with a different `0x61d601` meaning and fewer buttons. Important symbols are the small `reddo[]` table and `RC_MAP_REDDO`. Integration role is to let an MSI-family receiver reuse near-identical decode logic while swapping map semantics. Risk: the file itself documents divergence from a sibling remote, which is useful study context when debugging map selection issues.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-siemens-gigaset-rc20.c`
Purpose: RC5 keymap for the Siemens Gigaset RC20 remote, exported as `RC_MAP_SIEMENS_GIGASET_RC20`. It is a modern, compact table with standard navigation/color/EPG/channel-volume controls and a few specific functions like `KEY_SHUFFLE` and `KEY_FAVORITES`. Integration is conventional but notable because the copyright year is recent relative to many legacy maps. Risk: `KEY_SHUFFLE` for the “double-arrow” button is semantically approximate and may represent product-specific behavior rather than literal shuffle.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-snapstream-firefly.c`
Purpose: keymap for the SnapStream Firefly X10 RF remote, registered as `RC_MAP_SNAPSTREAM_FIREFLY` with `RC_PROTO_OTHER`. The table mixes media-center navigation with application launch keys (`KEY_AUDIO`, `KEY_IMAGES`, `KEY_DVD`, `KEY_TV`, `KEY_VIDEO`), letter keys A-D, and vendor/mouse-style functions. Integration likely depends on a non-IR transport that still feeds rc-core. Risk: `RC_PROTO_OTHER` and RF-specific semantics mean this is less reusable than IR-centric maps and more dependent on the matching hardware driver.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-streamzap.c`
Purpose: keymap for the Streamzap PC Remote using `RC_PROTO_RC5_SZ`, a Streamzap-specific RC5 variant with an extra bit. Important symbols are the dense `streamzap[]` transport/navigation/color-key table and `RC_MAP_STREAMZAP`. Integration role is to pair with receivers that already decode the slightly nonstandard protocol. Risk/study note: the comment about “almost, but not quite, RC-5” is the main protocol caveat; the keymap itself is otherwise conventional.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-su3000.c`
Purpose: RC5 keymap for the Geniatech HDStar/SU3000 remote, registered as `RC_MAP_SU3000`. It maps many STB functions, including colored buttons, EPG/menu/back, transport controls, audio/TV toggles, and directional navigation, with comments reflecting printed button legends. Integration is straightforward keymap registration. Risk: some mappings are semantically translated from remote labels rather than literal function (`KEY_AUDIO` for Snapshot, `KEY_OK` for Mute-labeled position), which can be surprising when auditing behavior.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tanix-tx3mini.c`
Purpose: NEC keymap for the Tanix TX3 mini STB remote, exported as `RC_MAP_TANIX_TX3MINI`. The map is Android/STB centric: color keys, navigation, home/back/menu, volume, prev/next, digits, subtitle, and delete. Integration is for Amlogic-style TV boxes using rc-core. Risk: some keys are repurposed as comments note (“mouse”, “1/a”), so UI-specific layers likely matter more than raw keycodes.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tanix-tx5max.c`
Purpose: NECX keymap for the Tanix TX5 max STB remote, registered as `RC_MAP_TANIX_TX5MAX`. It is similar in shape to the Pine64/TX3-style Android remotes, using extended scancodes and focusing on navigation/home/menu/back, digits, volume, and subtitle/mouse. Integration is purely keymap-level. Risk: button semantics are intentionally sparse and product-specific, so this map is not a general TV remote abstraction.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tbs-nec.c`
Purpose: legacy keymap for a TBS NEC-labeled remote, exposed as `RC_MAP_TBS_NEC` but marked `RC_PROTO_UNKNOWN`. Notable entries include `KEY_10CHANNELSUP/DOWN`, favorites, subtitle, EPG, zoom, menu/exit, and standard channel/volume/navigation controls. Integration depends on some external legacy decoder path rather than the NEC protocol enum. Risk: the name suggests NEC but the map deliberately avoids declaring a concrete protocol, which is an important maintenance clue.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-technisat-ts35.c`
Purpose: legacy keymap for the TechniSat TS35 remote, registered as `RC_MAP_TECHNISAT_TS35`. The table is compact and STB-oriented: digits, TV/media/power, navigation, EPG/back/menu/info, color keys, teletext, stop, and help. Integration is the standard register/unregister pattern, with anonymous `init_rc_map`/`exit_rc_map` names local to the TU. Risk: protocol remains `RC_PROTO_UNKNOWN`, so correctness depends on the bound receiver driver.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-technisat-usb2.c`
Purpose: RC5 keymap for the SkyStar HD USB / TechniSat USB2 remote, exported as `RC_MAP_TECHNISAT_USB2`. Important details are richer STB/media bindings like `KEY_VIDEO` for EXT, `KEY_REFRESH`, `KEY_LANGUAGE`, `KEY_PROGRAM`, and colored keys. Integration is conventional rc-core registration. Risk/study note: `MODULE_DESCRIPTION` still says “TechniSat TS35 remote controller keytable”, which looks like a copy/paste metadata mismatch rather than functional code.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-cinergy-c-pci.c`
Purpose: legacy keymap for the Terratec Cinergy C PCI remote, under `RC_MAP_TERRATEC_CINERGY_C_PCI`. The table covers digits, AV/video selection, EPG/info, navigation, color keys, channel/volume, and a large set of media/application buttons. Integration is standard. Risk: protocol is unspecified, and comments show some keys are mapped from consumer-facing labels like “DVD Menu”, “Pic”, or “Music”, so exact application semantics are external.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-cinergy-s2-hd.c`
Purpose: legacy keymap for the Terratec Cinergy S2 HD remote, registered as `RC_MAP_TERRATEC_CINERGY_S2_HD`. It is close to the PCI variant but with a few semantic differences such as `KEY_IMAGES`, `KEY_MEDIA`, `KEY_VCR`, and `KEY_ESC`. Integration role is again map-only. Risk: multiple Terratec maps with similar layouts mean choosing the correct `map_name` in the driver is important to avoid subtle misbindings.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-cinergy-xs.c`
Purpose: legacy keymap for the Terratec Cinergy Hybrid T USB XS remote, exported as `RC_MAP_TERRATEC_CINERGY_XS`. It mirrors much of the NEC-specific Cinergy XS map but uses short unknown-protocol scancodes and `KEY_AUX` instead of some other multimedia labels. Integration is intended for drivers that do not decode the explicit NEC form. Risk: coexistence with `rc-nec-terratec-cinergy-xs.c` suggests hardware/receiver differences; debugging wrong-map issues should compare these two files directly.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-slim-2.c`
Purpose: NEC keymap for the smaller 6x3 TerraTec slim remote, registered as `RC_MAP_TERRATEC_SLIM_2`. The table is intentionally tiny: mute, volume/channel, digits, zoom, again, and `KEY_POWER2`. Integration is simple and likely used by USB stick drivers bundling this remote. Risk: minimal key coverage means higher-level apps must not assume navigation/media keys exist.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-slim.c`
Purpose: NECX keymap for the 7x4 TerraTec slim remote, exposed as `RC_MAP_TERRATEC_SLIM`. Compared with slim-2, it adds navigation, record/playpause/stop, channel/volume, snapshot, EPG, and escape. Integration is the normal rc-map flow. Risk/study note: comments identify a fixed NEC extended address `0x02bd`, which is useful when correlating with raw captures or with similarly addressed remotes like Total Media In Hand.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tevii-nec.c`
Purpose: legacy keymap for a TeVii remote, registered as `RC_MAP_TEVII_NEC` but using `RC_PROTO_UNKNOWN`. The table is large and STB-heavy: menu/last/open/record/PVR/time/favorites/EPG/info/audio/subtitle/list and many `KEY_F1`..`KEY_F6`/mode/video-mode actions. Integration depends on the attached driver’s raw decode path. Risk: despite “nec” in the filename, this map does not declare NEC protocol, so protocol assumptions should come from the receiver driver, not the map name.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tivo.c`
Purpose: NEC32 keymap for TiVo remotes used with TiVo-branded IR transceivers, exported as `RC_MAP_TIVO`. Important details are support for checksum-passed alternate forms of some keys, broad DVR semantics (`KEY_MEDIA`, `KEY_VIDEO_NEXT`, thumbs as scroll up/down, Live TV, Guide, slow, aspect, clear), and explicit vendor-specific scancode space `0x3085xxxx`. Integration is central for the `mceusb` TiVo kit model. Risk: the file documents protocol oddities clearly; duplicate alternate scancodes are intentional compatibility entries, not mistakes.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-total-media-in-hand-02.c`
Purpose: RC5 keymap for the “Total Media In Hand_02” remote, under `RC_MAP_TOTAL_MEDIA_IN_HAND_02`. The table is media-center oriented with digits, stop/play/pause/record, arrows, zoom, snapshot, shuffle, channel/volume, and separate application power vs system power semantics. Integration is standard rc-core registration. Risk: there are two similarly named maps in this set, so device binding must distinguish the RC5 variant from the NECX variant.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-total-media-in-hand.c`
Purpose: NECX keymap for the original Total Media In Hand remote, exported as `RC_MAP_TOTAL_MEDIA_IN_HAND`. It uses the same `0x02bd` extended address family as TerraTec slim, but button semantics differ. Integration role is map lookup after NECX decode. Risk: shared address family with other remotes means correct `map_name` selection is essential; raw decode alone cannot pick the intended UX mapping.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-trekstor.c`
Purpose: NEC keymap for the TrekStor DVB-T USB Stick remote, registered as `RC_MAP_TREKSTOR`. The table is a standard TV/media navigation layout with home, OK, EPG, record, TV, transport, digits, and channel/volume controls. Integration is uncomplicated. Risk: `KEY_HOMEPAGE` for Home and `KEY_EPG` for Info/EPG reflect consumer labeling rather than one universal semantic.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tt-1500.c`
Purpose: RC5 keymap for Technotrend 1500 bundled remotes, exported as `RC_MAP_TT_1500`. It covers digits, arrows, colors, info/exit, text/mode/option/EPG/setup, volume/channel, and black-remote-only transport keys in the `0x153a`..`0x153f` range. Integration is a conventional rc-map module. Risk: one map spans grey and black remotes with partially different hardware, so missing-button behavior on one variant is intentional.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-twinhan-dtv-cab-ci.c`
Purpose: legacy keymap for the Twinhan DTV CAB CI remote, under `RC_MAP_TWINHAN_DTV_CAB_CI`. It is feature-rich: favorites/text/info/EPG, digits, navigation/editing keys, transport controls, capture/SAP/PIP/zoom, colored keys, and several generic `KEY_F20`..`KEY_F22`. Integration is legacy lookup only. Risk: use of function keys for vendor-specific actions means userspace often needs custom bindings to expose the intended features.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-twinhan1027.c`
Purpose: NEC keymap for the Twinhan VP1027 DVB-S remote, exported as `RC_MAP_TWINHAN_VP1027_DVBS`. The table is broad and PC-like, including list/media/screen/sleep/video/equal/minus, language/audio/subtitle, colored keys, and standard navigation/transport/digits. Integration is typical rc-core registration. Risk: many keys are application-centric rather than pure TV semantics, so portability across frontend stacks is limited.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-vega-s9x.c`
Purpose: NEC keymap for the Tronsmart Vega S9x remote, registered as `RC_MAP_VEGA_S9X`. It is a minimal Android/STB navigation map with power, mute, arrows, OK, home, back, menu, play/pause, and volume. Integration is straightforward. Risk: comments mark `KEY_MUTE` as “mouse”, showing one button’s printed meaning diverges from its kernel keycode.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-m1f.c`
Purpose: legacy keymap for the Compro Videomate K100/M1F remote, exposed as `RC_MAP_VIDEOMATE_K100`. It is one of the richer legacy maps, mixing tuner/video/radio/camera/search/navigation, transport keys, digits with star/hash, color keys, teletext, and app/window controls. Integration is standard map registration. Risk: multiple nonstandard keys (`KEY_NEW`, `KEY_CYCLEWINDOWS`, `KEY_ANGLE`, `KEY_SCREEN`) mean user-visible behavior is heavily frontend-dependent.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-s350.c`
Purpose: legacy keymap for the Videomate S350 remote, registered as `RC_MAP_VIDEOMATE_S350`. It combines TV/DVD/radio/media transport, digits, setup/EPG, navigation, subtitle/language/channel surf, snapshot, and two letter keys `KEY_A`/`KEY_B`. Integration is unchanged from other rc-map modules. Risk: several mappings are product-UX specific rather than protocol-driven, especially around TV/Video, SURF, and the letter keys.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-tv-pvr.c`
Purpose: legacy keymap for the Videomate TV PVR remote, exported as `RC_MAP_VIDEOMATE_TV_PVR`. The layout covers TV/DVD/radio source selection, transport controls, navigation, menu/setup/channel surf, digits, language, and sleep. Integration is purely via rc-core map lookup. Risk: compared with the S350 map this one is sparser and semantically shifted, so choosing the right map for a board family matters.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-videostrong-kii-pro.c`
Purpose: NEC keymap for the Videostrong KII Pro STB remote, registered as `RC_MAP_KII_PRO`. It mixes Android/STB and DVR semantics: colors, back/forward, prev/next song, PVR/EPG/info/subtitle/audio, home/TV/appselect/vendor(mouse), pageup/down, digits, and web/backspace keys. Integration is for set-top-box IR receivers. Risk: comments explicitly question some mappings (`KEY_FAVORITES` vs `KEY_F5`, `KEY_ENTER` vs `KEY_OK`, pageup/down vs channel up/down), so some assignments are approximate.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-wetek-hub.c`
Purpose: NEC keymap for the WeTek Hub STB remote, exported as `RC_MAP_WETEK_HUB`. The map is intentionally small: power, home, mute/mouse, navigation, back/menu, and volume controls. Integration is tailored to WeTek Hub boards. Risk: no numeric or transport coverage means this map assumes a UI-driven appliance rather than a full TV remote workflow.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-wetek-play2.c`
Purpose: NECX keymap for the WeTek Play 2 STB remote, registered as `RC_MAP_WETEK_PLAY2`. It is richer than the Hub map, including digits, sleep, home/back/config(mouse)/EPG/screen/menu rings, favorites, subtitle, paging, colored keys, transport controls, and record/play/stop. Integration is standard rc-map registration. Risk: several keycodes are chosen to preserve UI meanings (`KEY_CAPSLOCK`, `KEY_CONFIG`, `KEY_SCREEN`) and may require userspace interpretation.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-winfast-usbii-deluxe.c`
Purpose: legacy keymap for the Leadtek Winfast TV USB II Deluxe remote, exported as `RC_MAP_WINFAST_USBII_DELUXE`. The table is compact and focused on digits, snapshot/record/timeshift, volume/channel/surf/last, input modes, power, boss/PIP/fullscreen, OSD, and enter/dot. Integration is legacy rc-map registration. Risk: many functions are desktop-app specific rather than standardized consumer electronics semantics.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-winfast.c`
Purpose: broad legacy keymap for Leadtek Winfast remotes used by both `bttv` and `cx88`, under `RC_MAP_WINFAST`. Important details are its extensive coverage of tuner/audio/video/source, navigation, teletext, sleep, color keys, fine-tune, PIP, timeshift, menu/cancel/channel surf/subtitle/language, DVD/radio, and extra MCE-mode keys for newer variants. Integration role is shared compatibility across multiple capture drivers. Risk: comments show model-specific differences and inverted label meanings, so this map intentionally optimizes for cross-device support rather than one exact handset.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-x96max.c`
Purpose: NEC keymap for the X96-max STB remote, exported as `RC_MAP_X96MAX`. The table mixes navigation/home/menu/playback with digit entry, mute/config, EPG/mouse, and volume controls; comments also note a separate TV-control block that is not mapped here. Integration is for Android-box style IR receivers. Risk: some hardware buttons appear intentionally unsupported or delegated to TV programming logic, so the visible keymap is only a subset of the physical remote.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-xbox-360.c`
Purpose: RC6-MCE keymap for the Xbox 360 Universal Media Remote, registered as `RC_MAP_XBOX_360`. Important symbols include DVD/menu/title/display mappings, media/navigation/color keys, channel/volume, record, clear, digits, and Xbox-specific buttons like `KEY_LEFTMETA`; unlike most tables, entries are written `{KEY_..., scancode}` rather than `{scancode, KEY_...}` in the visible code. Integration target is rc-core’s RC6-MCE decode path. Risk/study note: that apparent field-order inversion is the standout item to verify against `struct rc_map_table`; if this is not a macro trick elsewhere, it would be ABI-sensitive and worth close inspection.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-xbox-dvd.c`
Purpose: keymap for the original Xbox DVD remote, exported as `RC_MAP_XBOX_DVD` with dedicated `RC_PROTO_XBOX_DVD`. The table is compact and media-focused: navigation/info, digits, angle/back, prev/next song, stop/rewind/ff/title/pause/play/menu. Integration depends on a protocol-specific decoder rather than generic NEC/RC5 logic. Risk: the map is tightly tied to a niche protocol, so reuse outside Xbox DVD receivers is unlikely.

## `sources/bpf-next/drivers/media/rc/keymaps/rc-zx-irdec.c`
Purpose: NEC keymap for the ZTE/Sanechips `zx-irdec` receiver, registered as `RC_MAP_ZX_IRDEC`. It maps digits, delete/mode, channel/volume/page controls, transport, navigation/menu/back/appselect/info/function keys, audio/mute/dot/setup/power. Integration is for SoC IR decode hardware using rc-core. Risk: several buttons are generic function/app keys, meaning user-visible behavior depends on platform conventions more than on the driver.

## `sources/bpf-next/drivers/media/rc/lirc_dev.c`
Purpose: core LIRC character-device bridge for rc-core, handling userspace read/write/ioctl/poll over `/dev/lirc*` and funneling raw/scancode events between kernel IR devices and userspace. Important symbols/configuration: `lirc_raw_event()`, `lirc_scancode_event()`, `lirc_transmit()`, `lirc_ioctl()`, per-open `struct lirc_fh` FIFOs, `lirc_register()/lirc_unregister()`, and `LIRCBUF_SIZE`. Dependencies are deep: rc-core internals (`rc-core-priv.h`), `uapi/linux/lirc.h`, KFIFO, cdev/class infrastructure, and optional BPF via `lirc_bpf_run()`. Risks/study notes: transmit validates duration sums and scancode encodability carefully, but read/write paths rely on correct driver_type setup; the gap-synthesis path for raw IR exists only for backwards compatibility and is intentionally invisible to BPF.

## `sources/bpf-next/drivers/media/rc/mceusb.c`
Purpose: full USB driver for Windows Media Center/eHome infrared transceivers, covering receive, transmit/blaster, device init, protocol quirks, wake/status queries, and many vendor-branded variants. Important symbols include the large USB ID/model tables, `struct mceusb_dev`, packet-format constants, `mceusb_tx_ir()`, `mceusb_process_ir_data()`, command helpers, deferred error recovery, and `mceusb_init_rc_dev()` that wires rc-core capabilities and default map selection (often `RC_MAP_RC6_MCE`, sometimes `RC_MAP_TIVO`/others). Dependencies span USB core, workqueues, rc-core raw IR APIs, device model, and vendor-specific emulator command protocol. Risks/study notes: this is protocol/transport heavy code with many hardware generations and inverted TX-mask quirks; parsing accepts IR data across URBs but rejects spanning command responses, and error recovery around endpoint halts/reset is an important integration hotspot.

## `sources/bpf-next/drivers/media/rc/meson-ir-tx.c`
Purpose: platform driver for Amlogic Meson IR transmit hardware, exposing an `RC_DRIVER_IR_RAW_TX` device. Important symbols are register definitions, `struct meson_irtx`, modulation setup via `meson_irtx_set_mod()`, FIFO encoding helpers for pulses/spaces, IRQ-driven FIFO refill, and runtime carrier/duty-cycle setters. Dependencies are platform/OF/clk/IRQ APIs plus rc-core TX hooks. Risks/study notes: `meson_irtx_check_buf()` enforces maximum encodable durations based on hardware timebases, and transmission completion is IRQ/completion-based, so buffer ownership and timeout behavior are the key areas to study.

## `sources/bpf-next/drivers/media/rc/meson-ir.c`
Purpose: platform receiver driver for Amlogic Meson IR blocks, supporting either raw/software decode on older SoCs or hardware NEC decode on newer ones. Important symbols are the register field macros, `struct meson_ir_protocol` timing table, `meson_ir_hw_decoder_init()`, `meson_ir_sw_decoder_init()`, IRQ handler paths for raw vs scancode mode, and per-compatible `meson_ir_param` match data. Dependencies include regmap, rc-core, OF matching, PM hooks, and NEC scancode conversion helpers. Risks/study notes: only NEC hardware decode is implemented in the visible protocol table; suspend/shutdown intentionally switch hardware back toward NEC defaults to support bootloader wake behavior.

## `sources/bpf-next/drivers/media/rc/mtk-cir.c`
Purpose: Mediatek IR receiver controller driver using raw pulse/space capture and software decoding via rc-core. Important symbols are SoC-specific register/field tables (`mt7623_data`, `mt7622_data`), the IRQ path that unpacks 17 registers of packed widths into alternating raw events, and probe-time clock/sampling configuration using `MTK_IR_SAMPLE`. Dependencies include clocks, platform/OF, raw MMIO, and rc-core raw event handling. Risks/study notes: hardware truncates at `MTK_CHKDATA_SZ * 4` samples, so long messages may lose the tail; the driver intentionally appends a synthetic trailing space when capture fills to help decoders recover partial messages.

## `sources/bpf-next/drivers/media/rc/nuvoton-cir.c`
Purpose: PnP driver for Nuvoton/Winbond CIR hardware, managing both active receive/transmit logic and a separate wake-capable CIR block with programmable wake sample FIFO. Important symbols are extensive register helpers, hardware detection/EFM access, `nvt_enable_cir()/nvt_disable_cir()`, wake FIFO programming via `nvt_ir_raw_set_wakeup_filter()` and sysfs `wakeup_data`, IRQ handling for RX FIFO events, and logical-device init for CIR plus CIR_WAKE. Dependencies are PnP, port I/O, rc-core raw decoding/encoding, sysfs attributes, and chip-specific constants from `nuvoton-cir.h`. Risks/study notes: this is a stateful Super-I/O driver with shared IRQ and wake logic; correct EFM sequencing, FIFO clears, and suspend/remove wake re-enable behavior are the main integration-sensitive parts.
