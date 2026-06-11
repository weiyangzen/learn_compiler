# Research: sources/bpf-next/include/trace/events/spmi.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/spmi.h`
- Purpose: traces SPMI bus read/write command boundaries and payload bytes.
- Important symbols/configuration: paired `*_begin` / `*_end` events for writes and reads record opcode, slave ID, 16-bit address, result, and copied payload bytes; `spmi_cmd` covers command-only operations.
- Dependencies/integration/risk/study notes: depends on SPMI opcode/addressing conventions from `linux/spmi.h`; integration is near the bus core rather than device drivers. Because payloads are copied exactly, this is strong for register-level debugging.
