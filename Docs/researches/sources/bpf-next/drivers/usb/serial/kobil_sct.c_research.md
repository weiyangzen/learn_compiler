# Research: sources/bpf-next/drivers/usb/serial/kobil_sct.c

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/kobil_sct.c`

- Purpose: usb-serial-style driver for KOBIL smart-card terminals, exposing device-specific APDU transport and limited serial control operations over interrupt endpoints and vendor control requests.
- Important symbols/configuration: `struct kobil_private` buffers an outbound APDU until a full protocol block is assembled, tracking `filled`, `cur_pos`, and `device_type`. Product IDs select behavioral differences between Adapter B/K, USBTWIN, and KAAN SIM. Request helpers `kobil_ctrl_send()` and `kobil_ctrl_recv()` wrap vendor control messages defined in `kobil_sct.h`.
- Data path/integration: open path queries hardware/firmware versions, optionally programs baud/parity/stop bits and resets queues, then starts the interrupt-in URB for some device types. `kobil_write()` accumulates bytes until a complete block is present, stops RX for some devices, sends the block in interrupt-out chunks (`port->interrupt_out_size`, typically 8 bytes), and then restarts RX.
- TTY/control behavior: driver provides `ioctl(TCFLSH)`, limited `tiocmget/tiocmset`, termios initialization, and termios updates for supported devices. USBTWIN and KAAN SIM explicitly reject many ioctl/control operations.
- Dependencies: uses usb-serial interrupt URBs rather than bulk endpoints, tty flip helpers, and protocol constants from `kobil_sct.h`. Transport semantics depend on APDU framing inferred from message length bytes inside `priv->buf`.
- Risks: write buffering is protocol-aware but minimally validated; malformed length fields could stall or mis-frame output. `write_room()` is stubbed to `8`. The code uses sleeps between interrupt-out chunks, so throughput and latency are device-tuned rather than robustly flow-controlled.
- Study notes: read `kobil_write()` carefully; it contains most of the device-specific protocol behavior, especially the differing “complete block” checks between Adapter B and the other models.
