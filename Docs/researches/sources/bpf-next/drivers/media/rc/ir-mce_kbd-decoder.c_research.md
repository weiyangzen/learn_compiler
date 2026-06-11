# Research: sources/bpf-next/drivers/media/rc/ir-mce_kbd-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-mce_kbd-decoder.c`
- rc-core raw decoder/encoder for Microsoft’s MCIR-2 keyboard/mouse IR protocol, producing direct input events rather than only remote-control scancodes.
- Key elements are the large `kbd_keycodes[]` translation table, the dual-mode decoder in `ir_mce_kbd_decode()`, keyboard timeout cleanup via `mce_kbd_rx_timeout()`, and mouse/keyboard event helpers.
- Depends on rc-core raw internals, timers, spinlocks, input event APIs, and also emits `lirc_scancode_event()` for userspace visibility.
- Risk/study point: keyboard key release is timeout-driven for nonzero scancodes, so missed timers or unusual frame loss can leave keys logically pressed until the timeout path clears them.
