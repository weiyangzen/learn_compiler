# Research: sources/bpf-next/drivers/input/keyboard/atakbd.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/atakbd.c`
- Purpose: minimal Atari keyboard frontend that translates Atari scancodes into Linux input events; low-level ACIA handling lives elsewhere in arch code.
- Important symbols/config: static `atakbd_keycode[]` table, global `atakbd_dev`, interrupt callback `atakbd_interrupt()`, and arch hook `atari_input_keyboard_interrupt_hook`.
- Dependencies/integration: depends on m68k Atari platform helpers (`atari_keyb_init()`, hardware presence macros, interrupt hook variables) plus the input core.
- Risks: only handles keyboard scancodes `< 0x73`; higher values are logged as likely mouse data; there is no filtering for unmapped zero keycodes before `input_report_key()`.
- Study notes: probe is entirely platform-gated (`MACH_IS_ATARI`, `ST_MFP`); this driver is intentionally thin because interrupt multiplexing is handled in `arch/m68k/atari/atakeyb.c`.
