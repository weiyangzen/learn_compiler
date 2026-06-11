# Research: sources/bpf-next/drivers/misc/ibmasm/dot_command.h

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/dot_command.h`
- Purpose: wire-format definition and helpers for the service-processor “dot command” protocol.
- Important symbols/configuration: packed `struct dot_command_header`; message type constants (`sp_write`, `sp_command_response`, `sp_event`, `sp_heartbeat`, etc.); `get_dot_command_size()` and `get_dot_command_timeout()` infer total payload length and timeout class from command bytes.
- Dependencies/integration: used everywhere IBM ASM builds, parses, or times dot commands.
- Risks/study notes: timeout policy is encoded by magic command-number checks; because the header is packed, code assumes exact on-wire layout.
