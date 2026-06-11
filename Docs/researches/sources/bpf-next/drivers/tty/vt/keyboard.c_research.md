# Research: sources/bpf-next/drivers/tty/vt/keyboard.c

Source group: `group-003393-1cbc52b60d4c`
Grouped report: `Docs/researches/groups/group-003393-1cbc52b60d4c_research.md`

## `sources/bpf-next/drivers/tty/vt/keyboard.c`
- Purpose: main VT keyboard/input path. Translates Linux input events into VT actions, escape sequences, UTF-8 text, lock/LED state changes, raw/mediumraw streams, and ioctl-visible keyboard configuration.
- Important symbols/config:
  - Handler dispatch tables: `k_handler[16]` for keysym types, `fn_handler[]` for special actions.
  - Global keyboard state: `kbd_table[]`, `key_down`, `shift_down[]`, `shift_state`, `diacr`, `dead_key_next`, keypad compose state, lock/LED fields.
  - Input integration: `kbd_handler`, `kbd_connect()/kbd_event()/kbd_disconnect()`, raw scancode helpers, `emulate_raw()`.
  - Unicode/composition: `to_utf8()`, `put_queue_utf8()`, `handle_diacr()`, braille path `k_brl*()`, modifier-aware CSI output `k_cur()`/`k_csi()`.
  - LED/tasklet path: `keyboard_tasklet`, `kbd_bh()`, `set_leds()`, optional LED trigger integration under `CONFIG_INPUT_LEDS && CONFIG_LEDS_TRIGGERS`.
  - Ioctl helpers: diacritic table get/set, keymap entry get/set, function-string tables, keycode remap, LED mode/state, keyboard mode/meta mode.
  - Tunables: module params `brl_timeout`, `brl_nbchords`.
- Dependencies:
  - Input subsystem (`input_handler`, injected events, keymaps, repeat, LEDs, sounds).
  - VT/core helpers from `vt.c` and console map APIs (`set_console`, `scrollback`, `conv_*`, `accent_table`, `vc_cons`).
  - TTY flip buffer APIs for emitting bytes.
- Integration role: sits between hardware/input devices and VT terminal semantics. It updates per-console keyboard mode state consumed by `vt.c`, drives LED state back to devices, and exposes configuration to `vt_ioctl.c`.
- Risks:
  - Multiple shared globals plus mixed locking (`kbd_event_lock`, `led_lock`, `func_buf_lock`, tasklet context) make race analysis important.
  - Some helpers note locking concerns explicitly (`FIXME: review locking for vt.c callers`).
  - Raw/mediumraw compatibility behavior is architecture-sensitive (`x86_keycodes`, SPARC special cases).
  - Keymap fallback logic for modifier-aware `KT_CUR`/`KT_CSI` is subtle and easy to regress.
- Study notes: start from `kbd_event()` -> `kbd_keycode()` -> notifier chain -> keysym dispatch. The main conceptual split is between input-layer keycodes, VT keymaps, and final emitted bytes/Unicode.
