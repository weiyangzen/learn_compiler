# Research: sources/bpf-next/include/rdma/ib_hdrs.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_hdrs.h`
Purpose: wire-header definitions and accessors for InfiniBand packet headers, including BTH/AETH/RETH/atomic/TID RDMA extended headers. Important symbols: protocol constants (`IB_BTH_*`, GRH masks, NAK codes), packed structs `ib_reth`, `ib_atomic_eth`, `ib_other_headers`, `ib_header`, and inline unaligned accessors plus LRH/BTH field extractors like `ib_get_lnh()`, `ib_bth_get_opcode()`, `ib_bth_get_qpn()`. Dependencies/integration: depends on `ib_verbs.h`, `linux/unaligned.h`, and `tid_rdma_defs.h`; this is binary-layout-sensitive code used by packet parsing/building paths. Risks are strong ABI/layout sensitivity (`__packed`, unaligned 64-bit fields), duplicated macro typo risk (`IB_SL_SHIFT` defined twice), and easy confusion between host and network order; study note: every accessor is designed to avoid direct field dereference on unaligned data.
