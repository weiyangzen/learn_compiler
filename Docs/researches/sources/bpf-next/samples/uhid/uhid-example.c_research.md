# Research: sources/bpf-next/samples/uhid/uhid-example.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/uhid/uhid-example.c`
- Purpose / key symbols: interactive UHID userspace sample that creates a virtual HID mouse plus keyboard LEDs, sends `UHID_INPUT` reports from keyboard commands, and parses kernel-to-device output reports to display LED changes.
- Dependencies / integration / risks / study notes: depends on `/dev/uhid`, `struct uhid_event`, a hardcoded HID report descriptor `rdesc`, termios noncanonical input, and `poll`; integration role is a complete userspace HID device emulator; study note is that the long comment block maps report-descriptor bytes to expected HID semantics, which is the main value of the sample.
