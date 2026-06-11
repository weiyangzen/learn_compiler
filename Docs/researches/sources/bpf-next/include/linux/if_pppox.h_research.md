# Research: sources/bpf-next/include/linux/if_pppox.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_pppox.h`
- Purpose: kernel-private PPP-over-X transport definitions, especially PPPoE/PPTP socket state and protocol registration.
- Important symbols: `pppoe_hdr()`, `struct pppoe_opt`, `struct pptp_opt`, `struct pppox_sock`, `pppox_sk()`, `struct pppox_proto`, registration/ioctl APIs, and socket state enum (`PPPOX_*`).
- Dependencies/integration: depends on netdevice, PPP channel infrastructure, skbuffs, workqueues, sockets, and UAPI PPPoX definitions.
- Risks: `struct pppox_sock` requires `struct sock` as first member; that layout is relied on by `container_of`. State flags are numeric, not bitmasks except `PPPOX_DEAD`, so code must use the intended comparisons.
- Study notes: this is core glue for transport-specific PPP sockets to plug into a generic PPPoX layer.
