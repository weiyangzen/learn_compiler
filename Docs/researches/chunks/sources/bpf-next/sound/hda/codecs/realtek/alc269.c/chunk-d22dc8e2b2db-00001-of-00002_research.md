## `sources/bpf-next/sound/hda/codecs/realtek/alc269.c`

Partial chunk for the Realtek ALC269-family HDA codec driver. It defines codec variant handling, model-specific fixups, pin overrides, coefficient/verb programming, suspend/resume behavior, jack/headset-button handling, LED control, speaker amp companion integration, and a large PCI/subsystem quirk table.

Purpose: adapt generic ALSA HDA codec parsing to many Realtek ALC2xx/ALC269-compatible laptops/desktops by applying per-codec and per-machine workarounds. Most logic is fixup-driven: `alc269_fixups[]` maps fixup IDs to `HDA_FIXUP_*` actions, and `alc269_fixup_tbl[]` maps vendor/subsystem IDs to those fixups.

Important symbols/configuration:
- `enum ALC269_TYPE_*`: codec variants such as `ALC269VB`, `ALC280`, `ALC282`, `ALC256`, `ALC245`, `ALC287`, `ALC700`.
- `alc269_parse_auto_config()`: chooses SSID NIDs per variant and calls `alc_parse_auto_config()`.
- Init/shutdown paths: `alc282_init/shutup`, `alc283_init/shutup`, `alc256_init/shutup`, `alc225_init/shutup`, `alc_default_init/shutup`, `alc294_init`, plus `alc269_suspend()` / `alc269_resume()`.
- `HALT_REALTEK_ALC5505`: compile-time path that keeps the ALC5505 DSP halted for power saving; changes suspend/resume DSP hooks into NOPs.
- Headset-button support: `alc_headset_btn_keymap`, `alc_headset_btn_callback()`, `alc_fixup_headset_jack()`, plus codec-specific enable/disable coefficient sequences.
- LED support uses several mechanisms: VREF pins (`vref_mute_led_set`, `vref_micmute_led_set`), GPIO (`alc*_fixup_hp_gpio_led` wrappers), and coefficient bits (`coef_mute_led_set`, `coef_micmute_led_set`).
- Companion amp integration: `comp_generic_fixup()`, CS35L41/TAS2781 helpers, Cirrus ACPI discovery, and playback hooks that enable/disable external amps.
- Vendor amp sequences: Samsung ALC298 amp v1/v2 and LG Gram Style 14 sequences program opaque coefficient/verb packs and install playback hooks.

Dependencies visible in this chunk:
- Includes `realtek.h`, Linux module/init headers, and directly includes helper C files: `../helpers/thinkpad.c`, `../helpers/ideapad_hotkey_led.c`, `../helpers/hp_x360.c`, `../helpers/ideapad_s740.c`.
- Uses ALSA HDA codec APIs: `snd_hda_codec_write/read`, `snd_hda_codec_set_pincfg`, `snd_hda_apply_pincfgs`, `snd_hda_override_conn_list`, `snd_hda_override_amp_caps`, jack callbacks, generic parser hooks, EAPD, GPIO, and power filters.
- Uses kernel subsystems for input hotkeys, LED class devices, ACPI/fwnode discovery, component binding, I2C/SPI ACPI device counting, DMI OEM strings, and sleep delays.

Integration role:
- This file is a dense quirk and hardware-programming layer between generic HDA parsing and real Realtek laptop designs.
- Fixups run at phases like `HDA_FIXUP_ACT_PRE_PROBE`, `PROBE`, `INIT`, `BUILD`, and `FREE`; many entries are chained, so ordering is part of behavior.
- The quirk table is ABI-relevant for hardware enablement: subsystem IDs select pin tables, verb sequences, external amp setup, mute LED behavior, jack routing, and DAC preferences.
- PCM hooks are used to toggle amps/GPIO/coefs around stream open/close/prepare/cleanup, so playback behavior depends on runtime callback registration.

Risks:
- Many sequences are undocumented “magic” coefficient writes. Small changes can cause no audio, pop noise, broken jack detection, LED inversion, or hardware amp misuse.
- Timing is hardware-sensitive: many paths use `msleep()` around headphone depop, jack sensing, GPIO toggles, and amp state changes.
- Fixup chaining is fragile; moving a fixup or changing `chained` vs `chained_before` can silently reorder pin overrides and hooks.
- Resource lifecycle matters for mic-mute hotkey input devices: allocation/register happens during pre-probe and unregister on free.
- Visible suspicious entry: `ALC236_FIXUP_DELL_DUAL_CODECS` has `.type = HDA_FIXUP_PINS` but assigns `.v.func = alc1220_fixup_gb_dual_codecs`; that union/type pairing looks inconsistent in this chunk.
- The chunk cuts off mid-quirk table after a Gigabyte entry, so later fixups, codec IDs, parser ops, and module registration are not visible here.

Study notes:
- Read by action phase first: PRE_PROBE mutates parser inputs, PROBE installs hooks/component managers, INIT programs runtime hardware state, BUILD renames/adds controls, FREE tears down.
- Track NIDs carefully: `0x14`, `0x17`, `0x19`, `0x1b`, `0x21`, `0x20`, `0x51`, and `0x58` recur with different meanings per codec/model.
- For hardware changes, identify both the fixup function and all quirk-table chains that reach it.
- Treat coefficient arrays and HDA verb tables as hardware ABI data, not ordinary refactorable constants.
