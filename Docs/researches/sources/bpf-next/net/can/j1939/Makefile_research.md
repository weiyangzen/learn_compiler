# Research: sources/bpf-next/net/can/j1939/Makefile

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/j1939/Makefile`
- Purpose: build recipe for the J1939 module.
- Important config: `obj-$(CONFIG_CAN_J1939) += can-j1939.o`.
- Composition: the aggregated object is built from `address-claim.o`, `bus.o`, `main.o`, `socket.o`, and `transport.o`.
- Integration role: confirms the visible files are only part of the module; `transport.o` is a key unseen dependency.
