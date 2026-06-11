# Research: sources/bpf-next/sound/usb/6fire/comm.h

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/comm.h`
- Purpose: communication runtime declaration for the 6Fire control path.
- Important symbols: `COMM_RECEIVER_BUFSIZE = 64`; `struct comm_runtime` contains chip pointer, embedded receive URB, receive buffer, serial byte, and function pointers `init_urb`, `write8`, `write16`.
- Dependencies/config: includes `common.h`.
- Integration role: abstraction boundary so MIDI/control code can use comm services without knowing packet setup details.
- Risks: `write16` prototype names parameters `vh, vl`, while implementation uses `vl, vh`; call sites must match position, not name.
- Study notes: embedded URB storage avoids separate URB allocation for the receiver.
