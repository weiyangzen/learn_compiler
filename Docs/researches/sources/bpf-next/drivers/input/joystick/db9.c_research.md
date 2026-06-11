# Research: sources/bpf-next/drivers/input/joystick/db9.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/db9.c`
- Purpose: parport-based driver for many DB9-era controllers and adapters: Atari/Amiga-style sticks, Sega Genesis pads, Saturn pads, CD32 pads, and variants.
- Important symbols/config: module params `dev`, `dev2`, `dev3` select `<parport#,type>`; `db9_modes[]` describes button/axis count, number of logical pads, and whether bidirectional mode is required; `db9_timer()` contains per-mode polling logic.
- Dependencies/integration: uses parport exclusive registration, timer-driven polling, and input devices per exposed pad. Saturn handling has dedicated packet read/report helpers with digital and analog subformats.
- Risks/study notes: protocol surface is large and multiplexed through one timer callback; Saturn path is the most complex and uses several type-specific wire formats; module init rejects underspecified params early, but runtime behavior still depends on correct electrical mode selection.
