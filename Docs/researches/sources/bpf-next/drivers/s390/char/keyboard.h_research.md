# Research: sources/bpf-next/drivers/s390/char/keyboard.h

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/keyboard.h`
- Purpose: local API and per-keyboard state definition for the s390 keyboard layer.
- Important symbols: `struct kbd_data` (port, keymaps, function strings, handler table, accent table, pending diacritic/sysrq), `NR_FN_HANDLER`, helper inlines `kbd_put_queue()` and `kbd_puts_queue()`.
- Dependencies/integration: imports tty/keyboard headers and exposes extern defaults (`ebc_key_maps`, `ebc_func_table`, `ebc_accent_table`, etc.) that `keyboard.c` clones into instance-local state.
- Risks/study notes: helpers push flip-buffer contents immediately on every call, so high-frequency use depends on tty buffering behavior; header explicitly notes the `key_maps` layout is non-obvious.
