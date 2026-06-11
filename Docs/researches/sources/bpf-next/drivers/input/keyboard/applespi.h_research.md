# Research: sources/bpf-next/drivers/input/keyboard/applespi.h

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/applespi.h`
- Purpose: shared local header for applespi event taxonomy used by the driver and tracepoints.
- Important symbols/config: `enum applespi_evt_type` distinguishes init/backlight/caps-lock commands and read-side IRQ/data/CRC events; `enum applespi_pkt_type` labels read/write/status packet directions.
- Dependencies/integration: consumed by `applespi.c` and `applespi_trace.h`; values are used for trace routing, not hardware protocol encoding.
- Risks: event bits are sparse and semantic-only; adding new event types requires coordinated trace/driver updates.
- Study notes: the enum is deliberately bit-based, which makes it easy to filter or extend trace categories later.
