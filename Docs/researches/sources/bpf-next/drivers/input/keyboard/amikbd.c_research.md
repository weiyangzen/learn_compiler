# Research: sources/bpf-next/drivers/input/keyboard/amikbd.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/keyboard/amikbd.c`
- Purpose: Amiga platform keyboard driver using direct CIAA serial-port hardware access.
- Important symbols: `amikbd_keycode[]` is the Amiga-to-Linux key table used during console keymap rewrite; `amikbd_interrupt()` performs the keyboard handshake and reports scancodes; `amikbd_init_console_keymaps()` rewrites VT maps at init when `CONFIG_VT` is enabled.
- Configuration/protocol: scancodes are active-low, release is encoded in bit 0, and codes `>= 0x78` are treated as keyboard/controller status messages. Caps Lock is handled specially as a toggle that emits press+release immediately.
- Dependencies/integration: tightly coupled to Amiga architecture headers and interrupts (`ciaa`, `IRQ_AMIGA_CIAA_SP`); registers as a platform driver named `"amiga-keyboard"`.
- Risks: hardware-specific direct register programming leaves no abstraction margin; reported key values are Amiga scan indices rather than a conventional per-device keymap setup, so behavior depends on surrounding input/console expectations.
- Study notes: this file is half hardware handshake, half legacy VT/keymap compatibility glue; the `CONFIG_VT` block matters if studying boot-console behavior.
