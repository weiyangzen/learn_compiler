# Research: sources/bpf-next/drivers/usb/serial/keyspan_usa28msg.h

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/keyspan_usa28msg.h`

- Purpose: protocol definition for USA18/19/28-class devices using the USA28 message layout.
- Important symbols/configuration: `struct keyspan_usa28_portControlMessage`, `struct keyspan_usa28_portStatusMessage`, global control/status/debug structs, and parity-related constants `RX_PARITY_BIT`/`TX_PARITY_BIT`.
- Integration role: `keyspan_usa28_send_setup()` serializes this control struct, while `usa28_instat_callback()` parses modem/status updates from `keyspan_usa28_portStatusMessage`. Comments also define TX/RX packet parity interleaving rules, though the current driver largely avoids parity synthesis.
- Dependencies: consumed by `keyspan.c` and tied to `msg_usa28` in `keyspan_device_details`.
- Risks: parity-capable packet formats are more complex than the current runtime handling suggests; `keyspan_usa28_send_setup()` even leaves `msg.parity = 0` with a comment. That implies incomplete feature coverage against the protocol’s documented capabilities.
- Study notes: compare the protocol comments with the driver’s simplified implementation to see which hardware features are intentionally unsupported.
