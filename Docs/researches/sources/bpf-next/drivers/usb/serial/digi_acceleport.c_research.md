# Research: sources/bpf-next/drivers/usb/serial/digi_acceleport.c

Source group: `group-003451-ae1dc89e3aeb`
Grouped report: `Docs/researches/groups/group-003451-ae1dc89e3aeb_research.md`

## `sources/bpf-next/drivers/usb/serial/digi_acceleport.c`
- Purpose: USB-serial driver for Digi AccelePort USB-2 and USB-4 adapters. It implements a device-specific command protocol split between normal per-port “in-band” traffic and a dedicated “out-of-band” control port.
- Important symbols/configuration: `struct digi_serial` tracks the shared OOB port and one-time startup; `struct digi_port` tracks per-port write buffering, modem signals, throttle state, and wait queues. The `DIGI_CMD_*` constants define the on-wire protocol, and the `digi_acceleport_2_device` / `digi_acceleport_4_device` descriptors expose different port counts plus an extra bulk endpoint used as OOB control.
- Dependencies: Built on `usb_serial` core callbacks, URBs, tty flip-buffer helpers, wait queues, and spinlocks. It relies on `usb_set_serial_data()` for driver-private state and `tty_*` helpers for baud/flow-control translation.
- Integration role: `digi_startup()` allocates shared serial-private state and the OOB port; `digi_port_probe()` allocates per-port state. `digi_open()` enables signal reporting, flushes FIFOs, and reapplies termios. Read callbacks demultiplex OOB status versus in-band data; write callbacks chain buffered output and wake the tty layer.
- Risks: Locking and wakeup behavior are subtle. Several paths sleep while coordinating `dp_write_urb_in_use`; lock ordering in `digi_set_modem_signals()` is fixed and would be fragile if reused differently. Close waits on transmit-idle and OOB flush acknowledgements with bounded timeouts, so disconnect/slow-device races can leave partially applied state. The baud-rate table is sparse and unsupported rates silently fall back to 9600.
- Study notes: The OOB channel is modeled as an extra usb-serial port at `num_ports`. `digi_write_inb_command()` carefully preserves ordering between buffered payload bytes and 4-byte command packets. Input packets are `[opcode][len][status?][data...]`; OOB responses are processed in 4-byte command tuples.
