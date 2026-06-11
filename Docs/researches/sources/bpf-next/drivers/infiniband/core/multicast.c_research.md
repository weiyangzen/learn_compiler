# Research: sources/bpf-next/drivers/infiniband/core/multicast.c

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/multicast.c`
- Purpose: SA-backed multicast membership manager for RDMA devices, including join serialization, local membership tracking, and event-driven recovery.
- Important symbols/config:
  - `mcast_client` registers per-device state with ib_core; `sa_client` is used for SA queries.
  - Core objects: `mcast_device` owns per-port `mcast_port`; each port holds an RB tree of `mcast_group`; each join request is a `mcast_member`.
  - Group/member state machines: `MCAST_*` enums for individual membership and group processing/error states.
  - Public APIs: `ib_sa_join_multicast`, `ib_sa_free_multicast`, `ib_sa_get_mcmember_rec`, `ib_init_ah_from_mcmember`.
- Dependencies:
  - Subnet administration APIs via `sa.h` and `ib_sa_mcmember_rec_query`.
  - RDMA cache/GID/AH helpers.
  - Ordered workqueue `mcast_wq` for serial group processing.
- Integration role:
  - Centralizes multicast group sharing: multiple consumers joining the same MGID on a port are coalesced into one tracked SA membership plus local refcounts per join-state type.
  - Reacts to port, LID, client re-register, and P_Key events by invalidating active memberships and re-driving state through workqueue recovery.
- Risks:
  - Join semantics depend on `cmp_rec()` compatibility checks; mismatched requests to same MGID are rejected even if MGID matches.
  - `mgid0` is treated specially by allowing duplicates in the RB tree insertion path; that behavior is visible here but rationale is external.
  - Group teardown and callback ordering rely on several refcounts/completions; misordered frees would be hard to debug.
- Study notes:
  - `mcast_work_handler()` is the control center: it drains pending joins, handles deferred leaves, and transitions groups between idle/busy/error.
  - `adjust_membership()` plus `get_leave_state()` explain why one SA group membership can represent several local membership flavors.
