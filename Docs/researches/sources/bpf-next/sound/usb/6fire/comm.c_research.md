# Research: sources/bpf-next/sound/usb/6fire/comm.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/comm.c`
- Purpose: low-level control/event transport for endpoint 1, including command packet formatting and async receive handling for MIDI-in messages.
- Important symbols: `usb6fire_comm_init_urb()` standardizes outbound interrupt URBs; `usb6fire_comm_receiver_handler()` resubmits the receive URB and forwards `0x10` packets to MIDI; `usb6fire_comm_init_buffer()` encodes device-specific request formats; `write8/write16` allocate short temporary buffers and send via `usb_interrupt_msg()`.
- Dependencies/config: depends on `struct comm_runtime`, `sfire_chip`, and optional `midi_runtime`; uses interrupt endpoint 1 for both send and receive.
- Integration role: foundational service used by `control.c` and `midi.c` for register writes and MIDI event ingress.
- Risks: receive handler silently ignores unknown packet types; dynamic allocation on every `write8/write16` is simple but not cheap; `COMM_FPGA_EP` is defined but unused here.
- Study notes: buffer format varies by request opcode (`0x02`, `0x12`, `0x20`-`0x22`), so protocol reverse-engineering lives here.
