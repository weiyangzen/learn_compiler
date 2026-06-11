# Research: sources/bpf-next/drivers/input/touchscreen/elo.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/elo.c`
- Purpose: serio driver covering four distinct legacy Elo serial protocols: modern 10-byte plus older 6-, 4-, and 3-byte variants.
- Important symbols: protocol-specific parsers `elo_process_data_10/6/3`; `elo_command_10()` sends command frames and waits for ACK/response using completion plus `serio_pause_rx`; `elo_setup_10()` queries controller identity and configures axes/pressure.
- Configuration/dependencies: depends on serio protocol `SERIO_ELO`; device ID `serio->id.id` selects protocol flavor and thus parsing/axis ranges.
- Integration role: `connect()` opens the serio port, possibly performs 10-byte protocol setup, then registers the input device; command path is only used for the 10-byte devices.
- Risks/study notes: 10-byte command mode multiplexes normal touch, ACK, and response packets through one stream, so state tracking via `expected_packet` is critical; older protocol parsers rely purely on framing bits and have no checksum.
