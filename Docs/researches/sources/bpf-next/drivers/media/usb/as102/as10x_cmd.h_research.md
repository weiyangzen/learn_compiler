# Research: sources/bpf-next/drivers/media/usb/as102/as10x_cmd.h

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as10x_cmd.h`
- Purpose: full AS10x wire-protocol schema for control requests/responses.
- Important symbols: `enum control_proc`, request/response unions for each command, packed `struct as10x_cmd_header_t`, packed `struct as10x_cmd_t`, and public helper prototypes.
- Dependencies/integration: consumed by every command helper, USB token definitions, and any frontend/driver logic that needs transport structs.
- Risks: this is ABI-critical packed layout. The protocol multiplexes many command bodies through one `union`, so request length correctness from callers is essential.
- Study notes: `HEADER_SIZE` and `SERVICE_PROG_ID/VERSION` are core protocol constants; context commands are special-cased and do not follow the common response format.
