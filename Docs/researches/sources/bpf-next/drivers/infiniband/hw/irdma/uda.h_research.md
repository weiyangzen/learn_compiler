# Research: sources/bpf-next/drivers/infiniband/hw/irdma/uda.h

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/uda.h`
- Purpose: declares UDA-facing public structs and thin helper wrappers for AH and multicast operations.
- Important symbols:
  - `struct irdma_ah_info`, `struct irdma_sc_ah`.
  - Entry points: `irdma_sc_access_ah`, `irdma_access_mcast_grp`.
  - Inline wrappers: `irdma_sc_create_ah`, `irdma_sc_destroy_ah`, `irdma_sc_create_mcast_grp`, `irdma_sc_modify_mcast_grp`, `irdma_sc_destroy_mcast_grp`.
- Dependencies:
  - Depends on `ETH_ALEN`, `struct irdma_sc_*` core types, and operation constants like `IRDMA_CQP_OP_CREATE_ADDR_HANDLE`.
- Integration role:
  - Provides the structured inputs that PUDA IEQ AH creation and any UD/multicast control path need to feed the UDA CQP layer.
- Risks:
  - `irdma_ah_info` mixes addressing, VLAN, QoS, and loopback flags into one object; incomplete initialization would be easy to miss.
- Study notes:
  - The inline wrappers mostly exist to bind fixed opcodes to the shared lower-level WQE builder.
