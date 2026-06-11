# Research: sources/bpf-next/drivers/input/keyboard/atkbd.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/atkbd.c`
- Purpose: full AT/PS/2 keyboard driver for serio ports, supporting translated/raw scan sets, LEDs, repeat rate control, reconnect/resume, firmware keymaps, Vivaldi top-row metadata, and long-standing platform quirks.
- Important symbols/config: central state in `struct atkbd`; default keymaps `atkbd_set2_keycode[]`, `atkbd_set3_keycode[]`, `atkbd_unxlate_table[]`; PS/2 command constants; module params `set`, `reset`, `softrepeat`, `softraw`, `scroll`, `extra`, `terminal`; sysfs attrs for runtime toggles and `force_release`.
- Dependencies/integration: built on serio + libps2, input core, delayed work, DMI/property APIs, and optional firmware properties (`linux,keymap`, `function-row-physmap`); registers as a `serio_driver`.
- Risks: scan translation state machine (`emul`, `release`, `xl_bit`) is subtle; runtime sysfs changes swap input devices live; many DMI quirks and “forced release” paths exist because hardware behavior is inconsistent; translated controllers can hide true device behavior and suppress certain keyboard types.
- Study notes: key processing separates protocol parsing from keymap lookup; reconnect fully reprobes the keyboard and reapplies LEDs/repeat; `scroll` repurposes special scancodes into wheel events; Vivaldi metadata is exposed only when firmware provides it.
