# Research: sources/bpf-next/drivers/usb/serial/navman.c

Source group: `group-003455-91499aa0f6ab`
Grouped report: `Docs/researches/groups/group-003455-91499aa0f6ab_research.md`

## `sources/bpf-next/drivers/usb/serial/navman.c`

Purpose: minimal receive-only usb-serial driver for specific Navman/Talon/Mobile Action GPS-like devices that deliver data over an interrupt endpoint and do not support host-to-device writes.

Important symbols/configuration:
- `id_table[]` matches two product IDs only.
- `navman_read_int_callback()` pushes interrupt payloads directly into the tty flip buffer and resubmits the interrupt URB.
- `navman_open()` simply submits `interrupt_in_urb`; `navman_close()` kills it.
- `navman_write()` always returns `-EOPNOTSUPP`, documenting the device as RX-only.
- Registration uses `.num_ports = 1` and `.read_int_callback`, not bulk callbacks.

Dependencies/integration role:
- Very small wrapper around usb-serial core, tty flip-buffer helpers, and interrupt URBs.
- Integrates as a single-port driver with almost no device-specific control path.

Risks:
- No termios customization or line-state handling; callers expecting normal serial semantics may be surprised.
- RX-only behavior is hard-coded and not negotiated.
- No explicit packet framing/validation beyond `urb->actual_length`.

Study notes:
- This file is useful as a baseline “minimal usb-serial driver”: identify IDs, submit interrupt URB on open, push bytes to tty, forbid writes.
- The TODO notes a future termios method should disable echo-related flags because the device cannot echo transmitted data.
