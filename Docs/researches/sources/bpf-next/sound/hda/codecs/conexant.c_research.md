# Research: sources/bpf-next/sound/hda/codecs/conexant.c

Source group: `group-004219-cffbf640362b`
Grouped report: `Docs/researches/groups/group-004219-cffbf640362b_research.md`

## `sources/bpf-next/sound/hda/codecs/conexant.c`
Purpose: large Conexant HDA codec driver family covering many codec IDs with generic HDA parsing plus extensive fixups for EAPD, headset/headphone mic handling, mute LEDs, dock layouts, OLPC XO DC-input mode, and board-specific pin configs.

Important symbols/configuration:
- `struct conexant_spec` extends `hda_gen_spec` with EAPD tracking, parse flags, OLPC XO state, LED GPIO state, and a special flag for `cx11880/sn6140`.
- EAPD support:
  - `cx_auto_parse_eapd()` collects EAPD-capable pins.
  - `cx_auto_turn_eapd()` and `cx_auto_vmaster_hook()` control them.
  - `cx_auto_vmaster_mute_led()` reuses EAPD for a mute LED on some systems.
- LED GPIO support:
  - `cxt_setup_mute_led()`, `cxt_update_gpio_led()`, `cxt_gpio_mute_update()`, `cxt_gpio_micmute_update()`.
- Headset/headphone-mic logic:
  - `cxt_fixup_headphone_mic()` and `cxt_fixup_headset_mic()` alter parser flags and install hooks.
  - `cxt_update_headset_mode()` switches merged-mode behavior based on selected input path.
  - `cx_fixup_headset_recog()` / `cx_process_headset_plugin()` / `cx_update_headset_mic_vref()` handle vendor-specific headset detection on CX11880/SN6140.
- OLPC XO path:
  - DC mode and bias are exposed as custom mixer controls.
  - `olpc_xo_update_mic_pins()` and `olpc_xo_capture_hook()` coordinate routing and recording LED behavior.
- Large fixup infrastructure:
  - Many `cxt_fixups[]` entries mix pin tables, verbs, function hooks, and ACPI LED helpers.
  - Separate quirk/model tables exist for `cxt5045`, `cxt5047`, `cxt5051`, and `cxt5066` families.
- Probe path:
  - `cx_probe()` chooses family behavior by vendor ID, picks matching fixups, parses pins with `spec->parse_flags`, optionally adds beep controls, runs generic auto-config, and enables `sync_write` on some buses.

Dependencies/integration:
- Depends on generic HDA parser, jack framework, beep framework, mute/micmute LED helpers, and included helper sources `helpers/thinkpad.c` and `helpers/ideapad_hotkey_led.c`.
- `spec->gen` hooks are used heavily: automute, capture sync, mic autoswitch, PCM capture hook, vmaster mute hook.
- Registers a broad device table spanning CX20xxx/CX20xxx-style codecs and newer CX11880/SN61xx parts.

Risks:
- This file carries a very large amount of board-specific policy and historical quirks; regression surface is high.
- Many behaviors are implemented through raw vendor verbs and magic pin NIDs.
- Included helper `.c` files increase coupling and make local reasoning harder.
- Some runtime behavior depends on subtle ordering between fixups, generic parse, and init hooks.

Study notes:
- The driver’s pattern is “generic parser plus family-specific fixups,” but the fixup layer is the real logic center.
- Start by tracing `cx_probe()`, then inspect the specific fixup family relevant to a given codec/vendor ID.
