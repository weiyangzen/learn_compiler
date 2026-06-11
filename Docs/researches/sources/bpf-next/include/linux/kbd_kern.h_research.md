# Research: sources/bpf-next/include/linux/kbd_kern.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kbd_kern.h`
- Purpose: internal keyboard/VT state definitions and helpers for console keyboard modes, locks, LEDs, and function-key tables.
- Important symbols:
  - `struct kbd_struct` fields: `lockstate`, `slockstate`, `ledmode`, `ledflagstate`, `kbdmode`, `modeflags`.
  - mode/lock constants like `VC_XLATE`, `VC_UNICODE`, `VC_CAPSLOCK`, `VC_REPEAT`.
  - helpers such as `vc_kbd_mode()`, `set_vc_kbd_led()`, `chg_vc_kbd_lock()`.
- Dependencies: TTY, interrupt, keyboard core headers, `MAX_NR_FUNC`, console types.
- Integration role: per-virtual-console keyboard policy object used by the VT/keyboard implementation.
- Risks: comments note ABI-sensitive LED ordering shared with `kd.h` ioctls; changing internal bit order would break userspace expectations.
- Study notes: most helpers are raw bit twiddles, so higher-level invariants must be enforced by callers.
