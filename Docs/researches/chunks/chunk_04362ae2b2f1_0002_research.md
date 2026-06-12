# Chunk Research: chunk_04362ae2b2f1_0002

Source: `sources/linux/sound/hda/codecs/realtek/alc269.c`
Line range: 7516-8869

## Scope

This chunk begins in the middle of the large `alc269_fixup_tbl[]` subsystem quirk table, then covers the vendor/model/pin quirk tables, the ALC269-family probe and remove paths, codec operation registration, HDA codec ID table, and module registration for the Realtek ALC269-compatible driver.

## APIs And Data Tables

- `alc269_fixup_tbl[]` tail, lines 7516-7921: continuing entries in the main subsystem quirk table. The visible entries map PCI subsystem IDs or codec subsystem IDs to fixup enum values using `SND_PCI_QUIRK(...)` and `HDA_CODEC_QUIRK(...)`. The visible part heavily covers Samsung, Gigabyte, MSI, Quanta, Huawei, many Clevo/System76-family IDs, Lenovo/ThinkPad/Yoga/Legion/ThinkBook systems, LG, TongFang, Xiaomi/Redmi, Positivo, Framework, Intel NUC, and other OEM systems. The table terminates with `{}` at line 7920. An `#if 0` block preserves old inactive quirk mappings for historical reference.
- `alc269_fixup_vendor_tbl[]`, lines 7923-7930: vendor-wide fallback quirks keyed only by subsystem vendor through `SND_PCI_QUIRK_VENDOR(...)`. It covers Acer, HP, Sony VAIO, Lenovo XPAD, and Huawei Matebook.
- `alc269_fixup_models[]`, lines 7932-8068: maps user-facing model strings to fixup IDs, allowing manual model selection. Names include generic modes such as `laptop-amic`, `headset-mic`, and many vendor or codec-specific aliases such as `tpt440-dock`, `alc298-samsung-amp-v2-4-amps`, `alc287-yoga9-bass-spk-pin`, and `alc245-fixup-bass-hp-dac`.
- Standard pin macros, lines 8070-8095: define reusable pin configuration fragments for ALC225, ALC256, ALC282, ALC290, ALC292, ALC295, and ALC298.
- `alc269_pin_fixup_tbl[]`, lines 8097-8493: exact pin-signature quirk table keyed by codec vendor ID, subsystem vendor, OEM label, fixup ID, and a list of expected pin default values. Entries cover HP, Acer, ASUS, Dell, Lenovo, Intel NUC, and others.
- `alc269_fallback_pin_fixup_tbl[]`, lines 8498-8527: relaxed pin quirk table. Its comment states that fallback matches only pins defined in the table, so only one fallback entry per vendor and codec should exist to avoid ambiguous multiple matches.
- `alc269_codec_ops`, lines 8796-8807: `struct hda_codec_ops` binding this codec family to probe/remove/build/init/event/power callbacks.
- `snd_hda_id_alc269[]`, lines 8812-8856: exported HDA codec ID table covering ALC215/221/222/225/231/233/234/236/245/255/256/257/269/270/274/275/276/280/282/283/284/285/286/287/288/289/290/292/293/294/295/298/299/300/623/700/701/703/711 and `HW8326`.
- `alc269_driver`, lines 8864-8867, and `module_hda_codec_driver(alc269_driver)`, line 8869: module-level registration for the HDA codec driver.

## Control Flow

`alc269_probe()` is the main control-flow entry point in this chunk.

1. It allocates and initializes `struct alc_spec` using `alc_alloc_spec(codec, 0x0b)`.
2. It sets baseline state: `shared_mic_vref_pin = 0x18`, `power_save_node = 0`, `en_3kpull_low = true`, `shutup = alc_default_shutup`, and `init_hook = alc_default_init`.
3. It switches on `codec->core.vendor_id` to classify the Realtek-compatible codec variant and install variant-specific hooks:
   - ALC269 uses `alc_get_coef0()` to distinguish VA/VB/VC/VD, may rename Acer platform type 1 to `ALC271X` or Lenovo T430 `17aa:21f3` to `ALC3202`, installs `alc269_shutup` and `alc269_fill_coef`, and applies coefficient setup immediately.
   - ALC282/283/255/256/257/215/245/225/287/294/623/700-family cases install specific `shutup` and `init_hook` callbacks where needed.
   - Several variants set `spec->gen.mixer_nid = 0` because they lack loopback mixer paths.
   - ALC236 disables `en_3kpull_low` on non-AMD PCI hosts; ALC257 always disables it.
   - ALC294 and ALC700 write Realtek coefficient bits during probe for jack or combo-jack behavior.
4. It checks node `0x51` parameters for `0x10ec5505`; if present, it marks `has_alc5505_dsp` and replaces the init hook with `alc5505_dsp_init`.
5. It runs `alc_pre_init(codec)`.
6. It picks fixups in layered order:
   - model/subsystem table via `snd_hda_pick_fixup(codec, alc269_fixup_models, alc269_fixup_tbl, alc269_fixups)`;
   - one explicit workaround clears `ALC282_FIXUP_ASUS_TX300` for codec ID `0x10ec0294` because the same SSID also appears on ASUS ROG Strix G17;
   - exact pin table via `snd_hda_pick_pin_fixup(..., true)`;
   - fallback pin table via `snd_hda_pick_pin_fixup(..., false)`;
   - vendor fallback table via `snd_hda_pick_fixup(codec, NULL, alc269_fixup_vendor_tbl, alc269_fixups)`.
7. It calls `find_cirrus_companion_amps(codec)` before applying pre-probe fixups, so ACPI-described companion amps can participate in later component binding.
8. It applies `HDA_FIXUP_ACT_PRE_PROBE`, parses custom defines, optionally enables beep node `0x01`, parses BIOS auto-config with `alc269_parse_auto_config(codec)`, optionally sets beep amp routing, applies `HDA_FIXUP_ACT_PROBE`, and returns success.
9. Any error after allocation jumps to `error`, calls `alc269_remove(codec)`, and returns the failing error code.

`alc269_remove()` frees component manager state from `spec->comps` if `spec` exists, then delegates generic cleanup to `snd_hda_gen_remove(codec)`.

`alc269_fill_coef()` is an init helper for `ALC269_TYPE_ALC269VB` only. It checks `alc_get_coef0(codec) & 0x00ff` and writes or updates Realtek coefficient indices for older VB revisions, including capless ramp-up clock control, class-D reset behavior, and HP output pin power-up.

## State

- `codec->spec` owns the allocated `struct alc_spec`.
- `spec->codec_variant` is the central variant classifier used by later initialization, fixups, and generic parser behavior.
- `spec->shutup` and `spec->init_hook` are per-variant callbacks selected during probe and may be overridden by the ALC5505 DSP check.
- `spec->gen.shared_mic_vref_pin`, `spec->gen.mixer_nid`, `spec->gen.beep_nid`, and `spec->gen.no_analog` feed generic HDA parser and control creation behavior.
- `spec->en_3kpull_low` controls Realtek jack/mic pull-down behavior and is set per codec/platform.
- `codec->fixup_id` is selected and sometimes explicitly reset before fixups are applied.
- `spec->has_alc5505_dsp` records companion DSP presence detected through node parameter reads.
- `spec->comps` is released on remove through the HDA component manager.

## Dependencies

This chunk depends on many declarations and helpers defined earlier in the same file or in the HDA/Realtek codec framework:

- Fixup enum IDs and fixup implementation table: `ALC*_FIXUP_*`, `alc269_fixups`.
- Generic HDA structures and matching macros: `struct hda_codec`, `struct hda_device_id`, `struct hda_quirk`, `struct hda_model_fixup`, `struct snd_hda_pin_quirk`, `HDA_CODEC_ID`, `SND_PCI_QUIRK`, `HDA_CODEC_QUIRK`, `SND_HDA_PIN_QUIRK`.
- Realtek helpers: `alc_alloc_spec`, `alc_get_coef0`, `alc_read_coef_idx`, `alc_write_coef_idx`, `alc_update_coef_idx`, `alc_fix_pll_init`, `alc_codec_rename`, `alc_pre_init`, `alc_auto_parse_customize_define`, `alc269_parse_auto_config`, `alc_build_controls`, `alc_init`, `alc269_suspend`, `alc269_resume`.
- Variant hooks referenced but not defined in this chunk: `alc_default_shutup`, `alc_default_init`, `alc269_shutup`, `alc282_shutup`, `alc282_init`, `alc283_shutup`, `alc283_init`, `alc256_shutup`, `alc256_init`, `alc225_shutup`, `alc225_init`, `alc294_init`, `alc222_shutup`, `alc222_init`, `alc5505_dsp_init`.
- Fixup/pin selection and application APIs: `snd_hda_pick_fixup`, `snd_hda_pick_pin_fixup`, `snd_hda_apply_fixup`.
- Generic parser/runtime APIs: `snd_hda_gen_remove`, `snd_hda_gen_build_pcms`, `snd_hda_gen_check_power_status`, `snd_hda_gen_stream_pm`, `snd_hda_jack_unsol_event`, `set_beep_amp`, `has_cdefine_beep`.
- Component and companion amp support: `hda_component_manager_free`, `comp_master_ops`, `find_cirrus_companion_amps`.
- Kernel module registration macros and metadata: `MODULE_DEVICE_TABLE`, `MODULE_LICENSE`, `MODULE_DESCRIPTION`, `MODULE_IMPORT_NS`, `module_hda_codec_driver`.

## Risks And Edge Cases

- The chunk starts mid-`alc269_fixup_tbl[]`; the table declaration, earlier entries, and full ordering constraints are outside this chunk. Ordering matters because more specific codec-SSID matches can be placed before PCI-SSID matches.
- Quirk table growth creates collision risk. The visible Lenovo section has comments about shared SSIDs and duplicate-looking IDs; matching order and choice between `HDA_CODEC_QUIRK` and `SND_PCI_QUIRK` are behaviorally significant.
- The fallback pin table intentionally performs partial matching. Its own comment warns that multiple fallback entries for the same vendor and codec are unsafe because one machine could match multiple partial signatures.
- `alc269_probe()` dereferences `codec->bus->pci->vendor` in the ALC236/HW8326 case without an immediately visible `codec->bus->pci` null check, unlike nearby rename checks. This likely relies on HDA codec instances in this path having PCI bus data, but the assumption is not proven within the chunk.
- The ALC5505 DSP check overrides any previously selected `init_hook`; variant-specific init hooks are replaced when node `0x51` reports `0x10ec5505`.
- Coefficient writes are hardware-revision specific and difficult to validate statically. Incorrect `alc_get_coef0()` interpretation or applying a fixup to the wrong codec can alter jack, speaker, amp, or power behavior.
- Manual model aliases in `alc269_fixup_models[]` can expose fixups beyond their original subsystem/pin scope. That is useful for overrides but can apply board-specific behavior to mismatched hardware.
- The explicit ASUS TX300/ROG Strix G17 workaround shows an existing known SSID collision; similar collisions may exist elsewhere in the visible tables.

## Unresolved Cross-Chunk References

- The beginning of `alc269_fixup_tbl[]`, including its declaration and earlier matching entries, is outside this line range.
- The definition of `alc269_fixups[]` and all referenced `ALC*_FIXUP_*` entries are outside this chunk.
- The implementations of most callback hooks selected in `alc269_probe()` are outside this chunk.
- The internals of fixup selection order in `snd_hda_pick_fixup()` and `snd_hda_pick_pin_fixup()` are external to this file/chunk.
- The meaning of pin default values such as `0x90170110`, `0x40000000`, and node IDs like `0x12`, `0x14`, `0x21`, and `0x51` is governed by HDA pin configuration conventions and helper code outside this chunk.
- The component-binding behavior implied by `find_cirrus_companion_amps()` and `spec->comps` is defined elsewhere.
