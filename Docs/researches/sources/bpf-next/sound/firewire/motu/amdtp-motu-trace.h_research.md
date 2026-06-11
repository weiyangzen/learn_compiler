# Research: sources/bpf-next/sound/firewire/motu/amdtp-motu-trace.h

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/motu/amdtp-motu-trace.h`
- Purpose: Defines tracepoints for inspecting MOTU packet SPH timestamps and embedded message words.
- Important symbols/configuration: `TRACE_EVENT(data_block_sph)` and `TRACE_EVENT(data_block_message)` capture source/destination node IDs, data block count, and per-block extracted arrays. Helper prototypes `copy_sph()` and `copy_message()` are implemented in `amdtp-motu.c`.
- Dependencies/integration: Included with `CREATE_TRACE_POINTS` from `amdtp-motu.c`; relies on `struct amdtp_stream` and FireWire node metadata.
- Risks: Debug-only, but dynamic arrays scale with `data_blocks`, so enabling tracepoints can add noticeable overhead on active streams.
- Study notes: Useful when studying SPH-based timing reconstruction in the MOTU stream code.
