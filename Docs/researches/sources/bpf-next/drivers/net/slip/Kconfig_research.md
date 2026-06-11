# Research: sources/bpf-next/drivers/net/slip/Kconfig

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/slip/Kconfig`
- Purpose: Kconfig definitions for SLIP, compressed SLIP support, smart keepalive/linefill, and six-bit SLIP encoding.
- Important symbols/configuration: `SLIP`, helper `SLHC`, optional `SLIP_COMPRESSED` selecting `SLHC`, plus `SLIP_SMART` and `SLIP_MODE_SLIP6`.
- Dependencies: `SLIP` depends on `TTY`; compression depends on `SLHC`.
- Integration role: Controls whether the serial-line networking driver and its header-compression helper are built.
- Risks/study notes: The text makes clear that `SLHC` is an internal helper symbol and that compressed SLIP is independent of raw SLIP data compression; it only compresses TCP/IP headers.
