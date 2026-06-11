# Research: sources/bpf-next/drivers/usb/serial/whiteheat.c

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/serial/whiteheat.c`
- Purpose: USB-serial driver for Connect Tech WhiteHEAT devices, including a pre-renumeration firmware loader path and the normal 4-port serial device path.
- Important symbols: `whiteheat_fake_device` handles the fake VID/PID and calls `ezusb_fx1_ihex_firmware_download()` for `whiteheat_loader.fw` then `whiteheat.fw`; `whiteheat_device` is the real `usb_serial_driver`; `COMMAND_PORT` is port 4 and is reserved for firmware command/control traffic.
- State and control flow: `whiteheat_command_private` serializes command-port URB use with a `mutex`, completion flag, waitqueue, and a small `result_buffer`; per-data-port state is only `whiteheat_private.mcr`.
- Integration role: `whiteheat_open()` starts the command port, sends firmware open/purge/setup commands, clears halts, then delegates data I/O to `usb_serial_generic_open()`; close is symmetric and reports TX completion before shutting down.
- Dependencies: usb-serial core callbacks, EZ-USB firmware downloader, termios helpers, `whiteheat.h` command/struct ABI, and bulk URB callbacks for command completion.
- Risks: `mcr` is explicitly noted as lacking locking; `firm_setup_port()` ignores the return value of `firm_send_command()`; `stop_command_port()` decrements `port_running` unconditionally, so mismatched open/close paths would underflow logical state; command replies other than a few known opcodes are only debug-logged.
- Study notes: the command plane is separate from the data plane; firmware replies are asynchronous and re-arm the command read URB in `command_port_read_callback()`, while normal TTY traffic stays on generic usb-serial paths.
