# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-timestamp.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-timestamp.c`
- Purpose: maintains hardware timestamp continuity by wrapping the controller’s 32-bit time base counter with Linux `cyclecounter`/`timecounter`.
- Important symbols/config: `mcp251xfd_timestamp_raw_read()`, delayed work `mcp251xfd_timestamp_work()`, and lifecycle helpers `mcp251xfd_timestamp_init/start/stop()`.
- Dependencies/integration: invoked from core start/stop and RX/TX timestamp helpers in `mcp251xfd.h`.
- Risks/study notes: delayed work periodically reads the counter to prevent wrap ambiguity; if raw reads fail, timestamps may become inaccurate but the driver does not hard-fail traffic.
