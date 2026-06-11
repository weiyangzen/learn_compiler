# Research: sources/bpf-next/drivers/media/rc/rc-main.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/rc-main.c`
- Purpose: main `rc-core` device/keymap/protocol/sysfs management layer that bridges hardware drivers to input, LIRC, raw decoders, and wakeup filtering.
- Important symbols: `protocols[]` metadata table, global keymap list `rc_map_list`, `rc_allocate_device()`/`rc_register_device()`/`rc_unregister_device()`, scancode table helpers, key event timers, and sysfs protocol/filter handlers.
- Keymap handling: `rc_map_get()` can autoload map modules; `ir_create_table`, `ir_resize_table`, `ir_establish_scancode`, `ir_update_mapping`, `ir_setkeycode`, and `ir_getkeycode` manage a sorted scancode→keycode map per device.
- Input/event flow: `rc_keydown`, `rc_keydown_notimeout`, `rc_repeat`, and `rc_keyup` drive `input_dev` events, repeat timers, LED feedback, and LIRC scancode notifications.
- Protocol/filter sysfs: `show/store_protocols`, `show/store_wakeup_protocols`, and `show/store_filter` expose runtime protocol enablement and scancode filtering; `ir_raw_load_modules()` requests decoder modules on demand.
- Registration flow: `rc_register_device()` allocates a minor, optionally prepares raw-event support, builds sysfs groups based on driver capabilities, registers LIRC before the input device, and starts the raw-event thread for raw receivers.
- Dependencies: input core, LED trigger API, ida, device/sysfs class support, LIRC hooks, and internal raw-event helpers from `rc-core-priv.h`.
- Risks: protocol/filter state is spread across device lock, raw-handler lock, timers, and input callbacks; wakeup filter validation depends on protocol-specific masks; dynamic module loading affects runtime behavior.
- Study notes: follow `rc_allocate_device()` → `rc_prepare_rx_device()` → `rc_register_device()` first; that sequence defines what a driver must populate and when raw-vs-scancode devices diverge.
