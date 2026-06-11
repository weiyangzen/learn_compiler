# Research: sources/bcc/libbpf-tools/tcptracer.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcptracer.h`
Shared event ABI for TCP tracer output. It defines the event type enum and an event struct with address unions, task, timestamp, family, PID, UID, netns, ports, and type. This file is the schema boundary between multi-probe kernel correlation and user-space display.
