# Research: sources/bpf-next/drivers/xen/pvcalls-front.h

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/pvcalls-front.h`
- Purpose: public internal header declaring the frontend socket-operation entry points.
- Important symbols/configuration: prototypes for `pvcalls_front_socket`, `connect`, `bind`, `listen`, `accept`, `sendmsg`, `recvmsg`, `poll`, and `release`.
- Dependencies/integration: includes `<linux/net.h>` and is meant to be consumed by code that plugs PV Calls into Linux socket dispatch.
- Risks: purely declarative; ABI drift between prototypes and definitions would be a compile-time problem.
- Study notes: this header defines the practical API surface of the frontend module.
