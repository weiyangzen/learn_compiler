# Research: sources/bpf-next/include/uapi/linux/serial.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/serial.h`
- Purpose: serial-port userspace configuration ABI, including classic `setserial`, RS485, and ISO7816 control structs.
- Important symbols/config: `struct serial_struct`, port type constants `PORT_*` up to `PORT_RSA`, I/O mode constants `SERIAL_IO_*`, `serial_icounter_struct`, `serial_rs485`, `serial_iso7816`.
- Dependencies/integration: used through tty/serial ioctls; includes `tty_flags.h` and `_BITUL`-based flag definitions.
- Risks: old `serial_struct` contains raw kernel-mapped addresses/pointers and many legacy fields. `serial_rs485` overlays padding with addressing-mode fields via union, so zeroing and flag gating matter.
- Study notes: this file mixes very old 8250-centric ABI with newer structured feature controls.
