# Research: sources/bpf-next/include/uapi/asm-generic/termbits-common.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/termbits-common.h`
Purpose: shared termios scalar typedefs and common flag/rate constants.

- Important symbols/config: `cc_t`, `speed_t`; input flags like `IGNBRK`, `ICRNL`; output flags like `OPOST`; base baud constants `B0..B38400`; modem/control bits `ADDRB`, `CMSPAR`, `CRTSCTS`; flow and flush constants `TCOOFF..TCION`, `TCIFLUSH..TCIOFLUSH`.
- Dependencies: none.
- Integration role: base layer for `termbits.h` and terminal ioctl/tty ABI definitions.
- Risks: constants are part of long-lived userspace ABI; later headers extend rather than replace them.
- Study notes: split between “common” and full `termbits.h` keeps core flag namespace reusable.
