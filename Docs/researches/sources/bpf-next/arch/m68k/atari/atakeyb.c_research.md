# Research: sources/bpf-next/arch/m68k/atari/atakeyb.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/atari/atakeyb.c`
- Purpose: Atari IKBD keyboard/mouse/joystick protocol handler and low-level command sender.
- Important symbols: IRQ hook pointers for MIDI/keyboard/mouse, `KEYBOARD_STATE`, `atari_keyboard_interrupt()`, `ikbd_write()`, many `ikbd_*` command helpers, and `atari_keyb_init()`.
- Dependencies: ACIA/MFP hardware, Atari keyboard/joystick headers, Linux input/keyboard infrastructure, and `request_irq()` on `IRQ_MFP_ACIA`.
- Integration role: parses multiplexed IKBD byte streams into keyboard/mouse/joystick events and exports device-control commands for other subsystems.
- Risks/study notes: overrun recovery is stateful and heuristic (`RESYNC`). Initialization busy-waits for self-test completion using `jiffies`. Many command helpers have no response validation. Hook-based integration means consumers must tolerate being called from IRQ context.
