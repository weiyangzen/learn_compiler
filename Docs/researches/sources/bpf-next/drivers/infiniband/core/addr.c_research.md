# Research: sources/bpf-next/drivers/infiniband/core/addr.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/infiniband/core/addr.c`
- **Purpose:** Core RDMA address-resolution engine translating IP/GID inputs into `rdma_dev_addr` data, including source interface selection, L2 destination lookup, and async retry/callback management.
- **Key symbols:** `struct addr_req` tracks in-flight async requests; global `req_list` + ordered `addr_wq` serialize retries; `addr4_resolve()/addr6_resolve()` perform route lookup; `fetch_ha()`/`dst_fetch_ha()`/`ib_nl_ip_send_msg()` resolve destination L2 addresses; `rdma_resolve_ip()` queues async work; `rdma_addr_cancel()` removes pending requests; `roce_resolve_route_from_path()` and `rdma_addr_find_l2_eth_by_grh()` are higher-level helpers.
- **Dependencies:** IPv4/IPv6 routing, neighbour tables, netevent notifier, RDMA netlink LS group, `ib_gid_attr`, `rdma_dev_addr`, SA path records, workqueues, RCU.
- **Integration role:** This is the glue between network routing state and RDMA transport setup. It supports direct neighbour resolution, userspace-assisted IB gateway lookup through RDMA netlink, and local-loopback translation to a usable physical netdevice.
- **Risks / study notes:** Concurrency/lifetime handling is the main complexity: requests are kept on a global list, requeued on `-ENODATA`, completed via callbacks outside the lock, and cancelation relies on removing list ownership before `cancel_delayed_work_sync()`. `resolve_by_gid_attr` temporarily rewrites `addr->net`/`bound_dev_if` from the SGID device and must restore defaults on exit. The immediate-success path still queues work so completion is always async.
