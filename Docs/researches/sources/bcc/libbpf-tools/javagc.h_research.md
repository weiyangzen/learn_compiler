# Research: sources/bcc/libbpf-tools/javagc.h

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/javagc.h`
Shared event payload for Java GC notifications. `struct data_t` contains CPU, PID, and timestamp/duration. Very small ABI surface; user space interprets `ts` as elapsed time on output, not as an absolute timestamp.
