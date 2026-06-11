# Research: sources/bpf-next/drivers/s390/char/keyboard.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/keyboard.c`
- Purpose: s390 EBCDIC keyboard translation/state engine plus VT-style ioctls for keymaps, function strings, and diacritic tables.
- Important symbols: `kbd_alloc()/kbd_free()`, `kbd_ascebc()`, dead-key flow via `handle_diacr()`, dispatch table `k_handler[]`, `kbd_keycode()`, and ioctl helpers `do_kdsk_ioctl()` / `do_kdgkb_ioctl()` / `kbd_ioctl()`.
- Dependencies/integration: consumes default maps/tables declared in `keyboard.h` externs; emits data through `kbd_put_queue()` / `kbd_puts_queue()` into a `tty_port`; uses console keyboard types/macros from Linux kbd headers.
- Risks: `kbd_keycode()` indexes hard-coded map slots (`0/1/4/5`) and assumes they exist; permission test in `kbd_ioctl()` is marked racy; ioctl paths mutate per-instance maps/tables and must preserve capability checks around `K_SAK`.
- Study notes: ASCII/EBCDIC translation is derived from current keymaps, not static tables; Unicode keys below `0xf0` are pushed as UTF-8, while Latin/dead/spec keys go through handler dispatch.
