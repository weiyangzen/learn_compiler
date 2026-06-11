# Research: sources/bcc/libbpf-tools/solisten.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/solisten.h`
Shared event layout for listen tracing. `struct event` packs address storage, PID, encoded `proto` (`family << 16 | type`), backlog, return code, port, and task name. This packed encoding is what allows the user-space formatter to reconstruct `TCPv4`/`UDPv6` style labels without another map lookup.
