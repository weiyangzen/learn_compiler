# Research: sources/bpf-next/drivers/usb/serial/keyspan_usa90msg.h

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/keyspan_usa90msg.h`

- Purpose: protocol definition for USA19HS/USA90 devices, which add explicit RX/TX mode controls and richer status accounting.
- Important symbols/configuration: `struct keyspan_usa90_portControlMessage` includes `setRxMode`/`rxMode`, `setTxMode`/`txMode`, separate RX/TX flow-control fields, immediate character send fields, and `portEnabled`. Status struct `keyspan_usa90_portStatusMessage` exposes counters and `portState`. Constants define flow-control modes and DMA/by-hand modes.
- Integration role: `keyspan_usa90_send_setup()` uses this layout and toggles DMA-vs-byhand modes based on baud; `usa90_indat_callback()` mirrors that distinction when decoding RX data; `usa90_instat_callback()` consumes the status struct.
- ABI/tooling relevance: the explicit mode fields explain why `keyspan.c` special-cases USA90 in write path sizing and read parsing.
- Risks: runtime behavior depends on a baud threshold (`57600`) rather than a negotiated capability field, so mismatches between host assumptions and firmware mode could corrupt data interpretation. Several status fields are not surfaced to tty users.
- Study notes: this header is the clearest explanation for the USA90-specific branches in `keyspan.c`.
