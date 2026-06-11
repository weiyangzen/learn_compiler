# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_verbs.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_verbs.h`
Purpose: VMware-side verb and attribute definitions plus function prototypes for the driver’s verbs implementation.

Important symbols: `union pvrdma_gid`, enums for link layer, MTU, port state, port flags, QP state/type, send/access flags, and structs like `pvrdma_port_attr`, `pvrdma_ah_attr`, `pvrdma_qp_attr`, and `pvrdma_srq_attr`. The function declarations mirror the implementation split across the PVRDMA source files.

Dependencies/integration: included by both the device ABI header and private driver header. It formalizes the data structures exchanged in commands and used in conversions.

Risks/study notes: bit enums such as `PVRDMA_QP_ATTR_MASK_MAX` and `PVRDMA_ACCESS_FLAGS_MAX` are used for mask truncation in inline helpers, so extending them changes runtime masking behavior.
