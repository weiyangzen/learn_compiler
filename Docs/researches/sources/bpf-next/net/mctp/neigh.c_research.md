# Research: sources/bpf-next/net/mctp/neigh.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/neigh.c`
- Purpose: neighbour table for mapping MCTP EIDs to link-layer addresses, with rtnetlink add/delete/dump support.
- Important symbols: `mctp_neigh_add/remove/lookup`, `mctp_neigh_remove_dev`, RTM handlers for NEIGH operations.
- Dependencies: per-net namespace state (`net->mctp.neighbours`), `mctp_dev` refs, RCU list traversal, rtnetlink parsing.
- Integration role: outbound route output consults this table to resolve next-hop EIDs into hardware addresses.
- Risks: teardown path in `mctp_neigh_net_exit` schedules RCU frees without explicit list deletion in this visible code, so correctness depends on namespace lifetime assumptions; no dynamic discovery logic is present here.
- Study notes: only static neighbours are supported in these handlers; lookup returns `-EHOSTUNREACH` when missing.
