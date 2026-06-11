# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_verbs.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_verbs.c`
- Purpose: allocates and configures low-level verbs objects for IPoIB: QPs, CQs, multicast attach/detach, and QP state transitions for the UD transport.
- Important symbols/configuration: `ipoib_init_qp()` moves the main UD QP through `INIT -> RTR -> RTS`; `ipoib_transport_dev_init()` sizes CQs to include CM overhead and selects QP create flags such as `IB_QP_CREATE_IPOIB_UD_LSO`, loopback blocking, and netdev-use flags based on device/kernel capabilities.
- Integration role: invoked from device init/cleanup paths in `ipoib_main.c`; returns the verbs resources later used by `ipoib_ib.c` and `ipoib_cm.c`. `ipoib_event()` translates IB async events into light/normal/heavy flush work.
- Dependencies: RDMA verbs/CQ/QP APIs, driver capability flags, and CM init/cleanup from `ipoib_cm.c`.
- Risks: CQ sizing depends on whether CM init succeeded and whether SRQ exists; underestimation would be serious. Event handling deliberately maps different IB events to different flush severities, so understanding those restart scopes is important for debugging device churn.
