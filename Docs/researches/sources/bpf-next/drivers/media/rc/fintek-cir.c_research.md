# Research: sources/bpf-next/drivers/media/rc/fintek-cir.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/fintek-cir.c`
- Purpose: PNP driver for Fintek LPC SuperIO CIR receivers/transceivers.
- Important symbols: config-mode register access, hardware detection, command-size parser, RX packet processing, `fintek_cir_isr`, and probe/remove/PM.
- Dependencies: SuperIO config ports, port I/O, IRQs, rc-core raw APIs, and register definitions from `fintek-cir.h`.
- Integration role: bridges a Fintek-specific byte-stream/command protocol into rc-core raw pulse/space events and wake support.
- Risks: parser state machine must distinguish command traffic from raw IR bytes correctly; probe assumes specific endpoint/config behavior from SuperIO logical devices; TX capability is detected but not implemented in the visible file.
- Study notes: RX data is copied into a software buffer first, then parsed into raw events; wake support is managed through a separate ACPI logical device.
