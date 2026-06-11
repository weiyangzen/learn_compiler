# Research: sources/bpf-next/drivers/usb/serial/keyspan_usa26msg.h

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/keyspan_usa26msg.h`

- Purpose: protocol contract for the USA26-style Keyspan firmware message format used by the main driver for control/status struct layout and RX/TX packet interpretation.
- Important symbols/configuration: `struct keyspan_usa26_portControlMessage`, `struct keyspan_usa26_portStatusMessage`, and global control/status/debug structs. Bit definitions like `USA_DATABITS_*`, `STOPBITS_*`, `USA_PARITY_*`, and RX error bits (`RXERROR_*`) are consumed directly by `keyspan.c`.
- Integration role: `keyspan_usa26_send_setup()` fills `keyspan_usa26_portControlMessage`; `usa26_instat_callback()` parses `keyspan_usa26_portStatusMessage`; `usa26_indat_callback()` interprets the documented RX framing rules.
- ABI/tooling relevance: struct field order is wire-format ABI. The driver depends on exact byte layout and on comments describing message semantics that are not expressed in code, such as alternating status/data pairs in RX error mode.
- Risks: header comments show merged semantics between older device families, so some field names encode dual meanings. Several behaviors are comment-only, which makes misuse easy if structs are changed without re-reading the protocol notes.
- Study notes: read this header together with `keyspan_usa26_send_setup()` and `usa26_indat_callback()`; the driver implementation follows the comment prose closely.
