# Research: sources/bpf-next/include/rdma/opa_addr.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/opa_addr.h`
- Purpose: OPA-specific address and LID/GID helper macros and validators.
- Important symbols: `OPA_SPECIAL_OUI`, `OPA_MAKE_ID`, `OPA_TO_IB_UCAST_LID`, `OPA_GID_INDEX`, multicast-range constants, `ib_is_opa_gid`, `opa_get_lid_from_gid`, `opa_is_extended_lid`, `opa_get_mcast_base`, `rdma_is_valid_unicast_lid`.
- Dependencies: `rdma/opa_smi.h`; uses `union ib_gid`, `IB_MULTICAST_LID_BASE`, and `rdma_ah_attr` helpers from the broader RDMA stack.
- Integration role: bridges OPA’s extended-LID encoding scheme with generic RDMA address-handle code.
- Risks: the valid-LID rules diverge between IB and OPA, so generic callers can easily make wrong assumptions. Multicast base calculations depend on correct bit-count constants.
- Study notes: the key design point is that one OPA GID slot can encode extended LID information via a special OUI in the interface ID.
