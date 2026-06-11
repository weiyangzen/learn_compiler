# Research: sources/bpf-next/drivers/input/keyboard/newtonkbd.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/newtonkbd.c`
- Purpose: simple serio driver for Apple Newton keyboards over RS232-like transport.
- Important symbols/config: fixed 128-entry `nkbd_keycode[]`; ISR masks with `NKBD_KEY` and interprets `NKBD_PRESS` as press flag; special byte `0xe7` is treated as end of init sequence and logged.
- Dependencies/integration: attaches via `SERIO_NEWTON`, registers a plain `EV_KEY|EV_REP` input device, no LED or command channel.
- Risks/study notes: unknown/non-mapped scancodes are silently ignored except `0xe7`; driver trusts transport framing completely and has no reset or reinit logic.
