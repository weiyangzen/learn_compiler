# Research: sources/bpf-next/net/atm/signaling.h

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/signaling.h`
- Purpose: public signaling-daemon interface for the ATM subtree.
- Important symbols: extern `sigd`, `sigd_enq2()`, `sigd_enq()`, `sigd_attach()`.
- Dependencies: ATM/ATMSVC core types.
- Integration role: lets `svc.c`, `ioctl.c`, and others interact with the signaling layer without pulling implementation details.
- Risks: API is thin and stateful; most invariants live in `signaling.c`.
- Study notes: `sigd_enq()` is the common convenience wrapper; `sigd_enq2()` is used when custom QoS/reply/session payload is needed.
