# Research: sources/bpf-next/drivers/input/keyboard/maple_keyb.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/maple_keyb.c`
- Purpose: Dreamcast Maple bus keyboard driver with periodic poll callback tied to Maple/VBLANK timing.
- Important symbols/config: `dc_kbd_keycode[256]` maps HID-like scancodes; `dc_scan_kbd()` handles modifier byte `new[0]` separately and diffs six-key rollover arrays `old[2..7]` vs `new[2..7]`; `dc_kbd_callback()` is the poll completion hook.
- Dependencies/integration: Maple subsystem (`maple_getcond_callback`), input core with `EV_KEY`, `EV_REP`, `MSC_SCAN`, and a global mutex used only for teardown coordination.
- Risks/study notes: logic for new key presses uses `ptr = memchr(old+2, new[i], 6)` and treats non-NULL as a press condition, which looks suspicious because presence in old buffer usually means no change; polling at `HZ/50` limits responsiveness and rollover fidelity.
