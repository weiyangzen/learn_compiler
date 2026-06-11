# Research: sources/bpf-next/net/tipc/discover.h

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/discover.h`
- Purpose: exports the discovery subsystem API.
- Important symbols/config: opaque `struct tipc_discoverer`; creation/reset/deletion APIs and notification hooks `tipc_disc_add_dest()` / `tipc_disc_remove_dest()`.
- Dependencies/integration: used by bearer/link setup code to manage periodic discovery and to feed incoming discovery frames into `tipc_disc_rcv()`.
- Risks: interface is intentionally thin; correctness depends on callers pairing create/delete and keeping bearer ownership consistent.
- Study notes: no wire-format details here; those live entirely in `discover.c`.
