# Research: sources/bpf-next/drivers/usb/gadget/function/u_serial.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_serial.h`
- Purpose: public API for USB gadget serial/TTY support.
- Key symbols: `struct f_serial_opts` tracks per-function configfs instance count and protocol selection; `struct gserial` is the USB-side port with endpoints, current CDC line coding, and connect/disconnect/send_break callbacks.
- Exported interface: request allocation helpers, line allocation/freeing, console toggles under `CONFIG_U_SERIAL_CONSOLE`, and USB link connect/disconnect/suspend/resume.
- Dependencies: USB composite and USB CDC definitions.
- Integration role: serial-capable function drivers embed `struct gserial`, allocate a tty line, then use this API to expose it to host and userspace.
- Risks: one `gserial` maps to one non-multiplexed tty line; callers must not assume multiplexing. `port_line_coding` is shared mutable state between function and tty glue.
- Study notes: this header documents the layering explicitly: gadget function owns control protocol, `u_serial` owns tty-style I/O glue.
