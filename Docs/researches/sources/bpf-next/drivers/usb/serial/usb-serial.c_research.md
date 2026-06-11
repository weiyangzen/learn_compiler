# Research: sources/bpf-next/drivers/usb/serial/usb-serial.c

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/usb-serial.c`
- Purpose: usb-serial core. It owns tty integration, minor allocation, endpoint discovery, port object lifecycle, dynamic registration of subdrivers, and default generic-operation wiring.
- Important symbols: global `serial_minors` IDR, `table_lock`, and `usb_serial_driver_list`; `usb_serial_port_get_by_minor()` returns a port with `disc_mutex` held and serial refcount bumped; `create_serial()/destroy_serial()` manage top-level lifetime.
- Integration flow: `usb_serial_probe()` finds the matching subdriver, runs optional subdriver `probe`, discovers endpoints, lets the subdriver compute port count, allocates `usb_serial_port` objects, wires URBs/buffers, runs `attach`, allocates minors, and registers `ttyUSB*` devices. `usb_serial_disconnect()` vhangups ttys, poisons URBs, unregisters ports, and calls subdriver `disconnect`.
- TTY/core interface: `serial_ops` delegates open/close/write/termios/modem-control to subdriver hooks, with USB runtime PM handled in `serial_port_activate()` and `serial_port_shutdown()`. `usb_serial_port_softint()` schedules deferred wakeups.
- Generic defaults: `usb_serial_operations_init()` fills missing hooks with `usb_serial_generic_*` implementations so simple drivers only need to override what is special.
- PM/registration: `__usb_serial_register_drivers()` creates one shared `struct usb_driver` for a module’s serial-driver array and wires suspend/resume/reset-resume through the core.
- Risks: endpoint-to-port mapping is positional unless a subdriver rewrites `epds`, so quirky hardware depends on careful subdriver fixups. Refcounting and `disc_mutex` are central to correctness. Attach callbacks returning `>0` are a special “device will disappear” path that callers need to understand.
- Study notes: this is the file that explains almost every subdriver’s shape. Read `usb_serial_probe()`, `serial_install()`, `serial_port_activate()`, and `usb_serial_operations_init()` first.
