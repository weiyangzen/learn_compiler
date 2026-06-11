# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/mcg.c

Source group: `group-001996-abb0978084c2`
Grouped report: `Docs/researches/groups/group-001996-abb0978084c2_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/mcg.c`
- Purpose: multicast group virtualization for SR-IOV. It intercepts SA multicast member join/leave traffic, maintains per-group/per-VF membership state, proxies needed joins/leaves to the real subnet manager, and fans responses back to guests.
- Important symbols:
  - Core structures: `mcast_group`, `mcast_member`, `mcast_req`.
  - Lookup/state: `mcast_find()`, `mcast_insert()`, `acquire_group()`, `release_group()`.
  - Wire/slave transport: `send_mad_to_wire()`, `send_mad_to_slave()`, `send_join_to_wire()`, `send_leave_to_wire()`, `send_reply_to_slave()`.
  - State machine: `mlx4_ib_mcg_work_handler()` with states `MCAST_IDLE`, `MCAST_JOIN_SENT`, `MCAST_LEAVE_SENT`, `MCAST_RESP_READY`.
  - Entry hooks: `mlx4_ib_mcg_demux_handler()` for inbound SA responses and `mlx4_ib_mcg_multiplex_handler()` for outbound VF requests.
- Dependencies/configuration:
  - Uses `mlx4_ib_send_to_wire()` / `mlx4_ib_send_to_slave()` from `mad.c`, RDMA SA MAD layout, per-port demux context from `mlx4_ib.h`, RB-tree storage, sysfs per-group attributes, and ordered workqueues.
  - Constants like `MAX_VFS`, `MAX_PEND_REQS_PER_FUNC`, and `MAD_TIMEOUT_SEC` shape queueing and cleanup behavior.
- Integration role: this is the multicast-specific control-plane layer underneath the MAD tunneling path. `mad.c` delegates SA `MC_MEMBER_REC` handling here before generic tunnel forwarding.
- Risks:
  - Refcounting is subtle: refs cover queued requests, scheduled work, and live SA membership. Bugs here can leak or prematurely free groups.
  - Timeout and cleanup paths race with normal responses; `cancel_delayed_work()`/`cancel_delayed_work_sync()` behavior matters.
  - `mgid0` is treated specially and can be relocated after SA assigns a real MGID; this is a non-obvious corner case.
  - Pending-request bookkeeping is per-group and per-function simultaneously; list consistency bugs would be hard to debug.
- Study notes: focus on the join path in `mlx4_ib_mcg_multiplex_handler()` -> `queue_req()` -> `mlx4_ib_mcg_work_handler()`, then the response reinjection path in `mlx4_ib_mcg_demux_handler()`.
