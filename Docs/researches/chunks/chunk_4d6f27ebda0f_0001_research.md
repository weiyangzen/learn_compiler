# Chunk Research: chunk_4d6f27ebda0f_0001

Source path: `sources/linux/sound/hda/codecs/realtek/alc269.c`
Line range: 1-7515

## Scope

This chunk contains the opening and main body of the Realtek ALC269-compatible HDA codec implementation. It defines codec variant IDs, auto-configuration parsing, codec-specific init/shutdown/resume helpers, headset key handling, LED and GPIO helpers, companion amplifier component binding, a large set of model-specific fixup callbacks, the complete `alc269_fixups[]` dispatch table, and the first portion of the subsystem quirk table `alc269_fixup_tbl[]`.

The chunk does not include the end of `alc269_fixup_tbl[]`, vendor/model fallback tables, pin quirk tables, probe/remove logic, codec ops, or module registration, which appear after the requested range.

## APIs and Entry Points

The visible exported-to-this-file entry points are static callbacks consumed later by HDA core fixup machinery:

- `alc269_parse_auto_config()` selects SKU/SSID pin candidates by `spec->codec_variant` and delegates to `alc_parse_auto_config()`.
- Init/shutdown callbacks include `alc282_init()`, `alc282_shutup()`, `alc283_init()`, `alc283_shutup()`, `alc256_init()`, `alc256_shutup()`, `alc225_init()`, `alc225_shutup()`, `alc222_init()`, `alc222_shutup()`, `alc_default_init()`, `alc_default_shutup()`, `alc294_init()`, and support routines such as `alc285_hp_init()` and `alc294_hp_init()`.
- PM callbacks `alc269_suspend()` and `alc269_resume()` wrap generic Realtek suspend/resume with ALC269VB power-output toggling and optional ALC5505 DSP handling.
- Headset button support is implemented by `alc_headset_btn_callback()`, `alc_enable_headset_jack_key()`, `alc_disable_headset_jack_key()`, and `alc_fixup_headset_jack()`.
- LED integration uses classdev callbacks `vref_mute_led_set()`, `vref_micmute_led_set()`, `coef_mute_led_set()`, and `coef_micmute_led_set()`, plus setup fixups for HP, Lenovo, Acer, and codec-family-specific wiring.
- Companion amplifier support is exposed through fixup callbacks for CS35L41, TAS2781, Yoga INT8866, Cirrus auto-discovery, Samsung/LG vendor-coef amp sequences, and generic component-manager glue.
- `alc269_fixups[]` maps symbolic fixup IDs to `HDA_FIXUP_FUNC`, `HDA_FIXUP_PINS`, `HDA_FIXUP_PINCTLS`, or `HDA_FIXUP_VERBS` handlers, with many chained fixups.
- `alc269_fixup_tbl[]` begins the PCI subsystem quirk mapping from vendor/subsystem IDs to entries in `alc269_fixups[]`.

Most functions are not externally visible C symbols, but they are API-like through function pointers, callback registration, or table references.

## Control Flow

Probe-time control flow is table-driven. The later probe code, outside this chunk, is expected to identify the codec variant, apply subsystem/pin/model fixups, call `alc269_parse_auto_config()`, build controls, and bind callbacks. Within this chunk, each fixup callback branches on `action` values such as `HDA_FIXUP_ACT_PRE_PROBE`, `HDA_FIXUP_ACT_PROBE`, `HDA_FIXUP_ACT_INIT`, `HDA_FIXUP_ACT_BUILD`, and `HDA_FIXUP_ACT_FREE`.

Common fixup phases:

- `PRE_PROBE`: modifies parser inputs before generic auto-parser runs. Examples include pin config overrides, `spec->parse_flags`, `spec->gen.preferred_dacs`, connection-list overrides, GPIO mask/dir/data defaults, suppressing auto mute/mic, and creating LED/input devices.
- `PROBE`: installs runtime hooks such as `spec->gen.pcm_playback_hook`, assigns automute hooks, initializes companion amp components, or sets default capture mux state.
- `INIT`: runs hardware sequences that must execute after codec init or resume, including coefficient programming, headphone depop sequences, jack-detect resets, GPIO toggles, and speaker amp enable preparation.
- `BUILD`: renames mixer controls after generic control creation.
- `FREE`: unregisters input devices or frees component-manager resources.

Power and init flow is highly hardware-sequenced. The codec init/shutdown helpers perform ordered coefficient writes, HDA verb writes, jack-detect checks, pin-widget updates, amp mute/unmute operations, and millisecond sleeps. Several helpers intentionally test whether headphone pins are sensed before applying long depop delays.

The fixup table chains are central control-flow edges. Many entries only apply a small pin or verb change and then chain into a more general fixup such as headset-mode handling, mute LED setup, ThinkPad ACPI integration, CS35L41/TAS2781 binding, DAC routing, or internal mic boost limiting.

## State

Primary mutable state is `struct alc_spec *spec = codec->spec`, especially:

- `spec->codec_variant` selects variant-specific SSID candidates and init/shutdown behavior.
- `spec->has_hs_key` enables headset button coefficient setup and jack keymap registration.
- `spec->no_shutup_pins`, `spec->ultra_low_power`, `spec->en_3kpull_low`, `spec->done_hp_init`, and `spec->no_internal_mic_pin` gate shutdown or parser behavior.
- `spec->gpio_mask`, `spec->gpio_dir`, and `spec->gpio_data` declare GPIO usage for amps, LEDs, hotkeys, and dock behavior.
- `spec->mute_led_nid`, `spec->cap_mute_led_nid`, polarity fields, and `struct alc_coef_led` descriptors define VREF-backed or COEF-backed mute LEDs.
- `spec->gen` fields carry generic-parser state: stream templates, hooks, preferred DACs, auto-mute behavior, current mux, input pins, mixer node, vmaster LED hook, and mute bits.
- `spec->kb_dev` and `spec->alc_mute_keycode_map` store the synthetic mic-mute input device.
- `spec->comps` tracks external amp component-manager state and ACPI notification binding.
- `spec->num_speaker_amps` controls Samsung and LG vendor coefficient amp loops.

Codec-local and HDA core state is also mutated via pin config caches, connection list overrides, widget capability overrides, amp capability overrides, jack callbacks, power filters, power-save flags, and codec coefficient registers.

## Dependencies

This chunk depends heavily on Realtek/HDA helper infrastructure from `realtek.h` and nearby helper includes:

- Generic HDA parser and jack APIs: `alc_parse_auto_config()`, `snd_hda_gen_update_outputs()`, `snd_hda_gen_hp_automute()`, `snd_hda_jack_detect_enable_callback()`, `snd_hda_jack_set_button_state()`, `snd_hda_jack_bind_keymap()`, `snd_hda_jack_add_kctl()`, `snd_hda_apply_pincfgs()`, `snd_hda_override_conn_list()`, and pin target/cache helpers.
- Realtek coefficient helpers: `alc_read_coef_idx()`, `alc_write_coef_idx()`, `alc_update_coef_idx()`, `alc_write_coefex_idx()`, `alc_update_coefex_idx()`, `alc_process_coef_fw()`, and `alc_get_coef0()`.
- Generic Realtek fixups defined elsewhere: `alc_fixup_gpio2`, `alc_fixup_gpio4`, `alc_fixup_sku_ignore`, `alc_fixup_headset_mic`, `alc_fixup_headset_mode`, `alc_fixup_headset_mode_no_hp_mic`, `alc_fixup_disable_aamix`, `alc_fixup_micmute_led`, `alc_fixup_inv_dmic`, `alc_fixup_dell_xps13`, `alc_fixup_auto_mute_via_amp`, `alc_fixup_hp_gpio_led`, `alc_update_gpio_led`, and others.
- Included helper source files: `../helpers/thinkpad.c`, `../helpers/ideapad_hotkey_led.c`, `../helpers/hp_x360.c`, and `../helpers/ideapad_s740.c`.
- Linux subsystems: input (`input_allocate_device()`, `input_register_device()`, key events), LED class devices, DMI OEM strings, ACPI/fwnode discovery, component framework, I2C/SPI ACPI resource counting, runtime PM/power filters, and HDA codec regmap.

The subsystem quirk table depends on macros such as `SND_PCI_QUIRK()` and `HDA_CODEC_QUIRK()` and on fixup IDs declared in the large enum.

## Fixup Table Content

The enum from line 3818 onward defines a large namespace of `ALC*_FIXUP_*` IDs covering Acer, ASUS, Dell, HP, Lenovo, Samsung, LG, Huawei, Framework, Sony, Fujitsu Lifebook, Intel NUC/reference, Medion, TongFang, Infinix, Chuwi, Positivo, Star Labs, and other systems.

`alc269_fixups[]` begins at line 4194 and is complete in this chunk. It includes:

- Pin override fixups for missing or wrong BIOS pin configurations.
- Verb fixups that write HDA verbs directly, often to vendor coefficient NID `0x20` or pin widgets.
- Function fixups that implement conditional logic, multi-phase behavior, runtime hooks, or external component binding.
- Chained fixups that compose model-specific quirks with reusable behavior.

Repeated fixup themes include headset mic no-presence workarounds, combo jack mode selection, internal microphone boost limiting, inverted DMIC handling, mute and mic-mute LED wiring, GPIO amp toggles, speaker/subwoofer/bass speaker pin restoration, DAC routing constraints, disabling unusable DACs or mixer nodes, jack detect resets, PC beep passthrough control, and external smart amp binding.

The visible portion of `alc269_fixup_tbl[]` maps exact subsystem IDs to these fixups. The range includes the full Acer and Dell clusters, a long HP cluster, and then a large ASUS cluster ending in the Samsung Galaxy Book entries by line 7515. The table continues after this chunk.

## Risks and Fragility

The largest risk is hardware sequencing. Many coefficient writes are magic values derived from vendor behavior or bug reports; ordering, delays, and conditional jack sensing are part of the behavior. Seemingly small refactors can introduce pops, muted speakers, broken headset detection, or amp damage. Comments explicitly warn that some amps are disabled before init to avoid physical damage.

The fixup chain graph is fragile. A fixup may rely on chained setup executing before or after it via `.chained`, `.chain_id`, or `.chained_before`. Changing an ID, moving table entries without preserving enum order, or dropping a chain can silently remove LED, headset, DAC, or amp setup for many machines.

Several callbacks install global-ish hooks in `spec->gen`, such as `pcm_playback_hook`, `automute_hook`, `hp_automute_hook`, and `power_hook`. Multiple chained fixups can compete for these slots; the final ordering determines runtime behavior.

The companion amp logic depends on ACPI HIDs, bus type detection, fwnode properties, and component-manager lifetime. Mismatches in count or match string can leave external amps unbound or powered incorrectly.

Input device and LED classdev registration occurs during fixup phases. Error paths usually return early, but chained fixups may still have partially modified GPIO or coefficient state.

Some code paths are codec-ID-specific despite sharing subsystem IDs. `alc298_fixup_lenovo_c940_duet7()` chooses one fixup for ALC298 and another otherwise; `alc285_fixup_asus_ga403u()` applies an inverted DMIC fixup only when the codec ID is not ALC285. These are easy to break if matching is simplified.

The visible quirk table includes duplicate subsystem IDs with different matching macros in a few places. Exact matching order and codec-aware matching behavior must be preserved by the later table-processing code.

## Unresolved Cross-Chunk References

- The final probe/remove path that selects variants, applies `alc269_fixup_tbl[]`, calls `alc269_parse_auto_config()`, and registers `alc269_codec_ops` is outside this chunk.
- The end of `alc269_fixup_tbl[]`, `alc269_fixup_vendor_tbl[]`, `alc269_fixup_models[]`, pin quirk tables, fallback pin quirk table, codec ID table, and module driver registration are outside the requested range.
- Many helper functions referenced here are defined in `realtek.h`, sibling Realtek codec files, or included helper `.c` files; their exact semantics are inferred only from call sites in this chunk.
- The behavior of `HDA_CODEC_QUIRK()` relative to `SND_PCI_QUIRK()` and exact lookup precedence is outside this chunk.
- The complete chain reachability from subsystem ID to final applied actions cannot be fully validated until the remainder of the quirk table and the HDA fixup application code are read.
