# Research: sources/bpf-next/drivers/infiniband/core/mad_priv.h

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/mad_priv.h`
- Purpose: private definitions backing the MAD core and RMPP implementation.
- Important symbols/config:
  - Queue sizing constants (`IB_MAD_QP_SEND_SIZE`, `IB_MAD_QP_RECV_SIZE`, min/max bounds, SG counts).
  - Registration table limits: `MAX_MGMT_CLASS`, `MAX_MGMT_VERSION`, `MAX_MGMT_OUI`, `MAX_MGMT_VENDOR_RANGE2`.
  - Core private structs: `ib_mad_private`, `ib_mad_agent_private`, `ib_mad_send_wr_private`, `ib_mad_qp_info`, `ib_mad_port_private`, and vendor/class/method registration tables.
  - `enum ib_mad_state` defines the send WR state model used throughout `mad.c`.
  - Lockdep-only state assertion helpers `expect_mad_state*()` and `not_expect_mad_state()`.
- Dependencies:
  - Public RDMA headers `rdma/ib_mad.h`, `rdma/ib_smi.h`, `rdma/opa_smi.h`.
  - Linux workqueue/completion/refcount/list infrastructure.
- Integration role:
  - Establishes the in-memory ABI between `mad.c` and `mad_rmpp.c`; both files depend on exact field layout and semantics.
  - Encodes that each port has two core QPs (`IB_MAD_QPS_CORE`: QP0/QP1 minimum).
- Risks:
  - `ib_mad_private` and header structs are `__packed`; any field changes affect DMA buffer layout and completion container logic.
  - `union { completion comp; rcu_head rcu; }` in `ib_mad_agent_private` requires correct phase separation between shutdown waiting and final `kfree_rcu`.
- Study notes:
  - `send_list`, `wait_list`, `backlog_list`, and `rmpp_list` are distinct queues with different ownership/lifetime rules.
  - `ib_mad_send_wr_private` embeds both verbs send state and RMPP transport state; many bugs in `mad.c` are really about these mixed responsibilities.
