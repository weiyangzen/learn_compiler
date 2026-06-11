# Research: sources/bpf-next/include/rdma/ib_pack.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_pack.h`
Purpose: generic pack/unpack support and protocol layout constants for IB/UD packet header construction. Important symbols: byte-count constants (`IB_LRH_BYTES`, `IB_GRH_BYTES`, etc.), `struct ib_field` descriptor model, the `IB_OPCODE()` macro-driven opcode enum, unpacked header structs (`ib_unpacked_*`, `ib_ud_header`), and APIs `ib_pack()`, `ib_unpack()`, `ib_ud_ip4_csum()`, `ib_ud_header_init()`, `ib_ud_header_pack()`. Dependencies/integration: used where software must synthesize or parse UD/IBoE packets using field descriptors rather than direct packed structs. Risks are descriptor correctness and host/network-bitfield handling, since bugs here affect binary wire format rather than local logic; study note: pair this with `ib_hdrs.h` to separate “packed on-wire structs” from “descriptor-based assembly”.
