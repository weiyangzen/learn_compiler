# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_loc.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_loc.h`
- Purpose: internal cross-module interface for RXE.
- Important symbols: prototypes for AV, CQ, multicast, mmap, MR/MW, net, QP, SRQ, requester/sender/receiver/completer, ICRC, and optional ODP helpers; includes several useful inline QP helpers.
- Dependencies: spans the whole RXE implementation.
- Integration role: main internal contract header tying all RXE source files together.
- Risks: broad surface area means prototype drift is a maintenance risk; conditional ODP stubs must match call expectations.
- Study notes: use this as the navigation index for RXE subsystem boundaries.
