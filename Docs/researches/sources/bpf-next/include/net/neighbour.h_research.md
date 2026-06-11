# Research: sources/bpf-next/include/net/neighbour.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/neighbour.h`
Purpose: generic neighbor cache framework used by ARP, ND, and related subsystems. Important symbols include NUD state masks, tunable indices (`NEIGH_VAR_*`), `neigh_parms`, `neigh_statistics`, `neighbour`, `neigh_ops`, proxy-neighbor structures, hash/table definitions, lookup/update/output helpers, refcount helpers, and proc/sysctl interfaces. Dependencies are heavy: netdevice, skbuff, RCU, workqueues, sysctl, rtnetlink, and tracker support; integration role is the reusable L2/L3 neighbor resolution engine for multiple protocols. Risks/study notes: correctness depends on a mix of RCU, locks, seqcount, timers, and refcounts; fast-path helpers like `neigh_output()` may bypass full resolution if cached HH data is valid; table/hash APIs are central and easy to misuse if lifetime rules are ignored.
