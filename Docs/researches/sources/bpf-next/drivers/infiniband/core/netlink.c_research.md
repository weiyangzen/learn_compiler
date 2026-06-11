# Research: sources/bpf-next/drivers/infiniband/core/netlink.c

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/netlink.c`
- Purpose: common RDMA netlink transport/dispatch layer shared by multiple RDMA netlink clients.
- Important symbols/config:
  - `rdma_nl_types[]` stores per-client callback tables and an `rw_semaphore` guarding unregister vs in-flight commands.
  - `is_nl_msg_valid()` hardcodes supported client op-counts and uses `BUILD_BUG_ON(RDMA_NL_NUM_CLIENTS != 6)` to force updates when protocol count changes.
  - Public helpers: `rdma_nl_register`, `rdma_nl_unregister`, `rdma_nl_unicast`, `rdma_nl_unicast_wait`, `rdma_nl_multicast`, `ibnl_put_msg`, `ibnl_put_attr`, `rdma_nl_chk_listeners`.
- Dependencies:
  - Linux netlink core, per-net RDMA socket storage via `rdma_dev_net`, and protocol constants from `rdma/rdma_netlink.h`.
  - `core_priv.h` for RDMA net namespace plumbing.
- Integration role:
  - Validates incoming RDMA netlink message type/op, lazily `request_module()`s missing client handlers, enforces admin capability when flagged, and routes to `.doit` or `.dump`.
  - Owns the per-net namespace RDMA netlink socket creation/destruction.
- Risks:
  - Callback table lifetime depends on unregister taking the write semaphore while readers hold read semaphore; handlers themselves must still tolerate device/module teardown.
  - Only NLDEV is allowed outside `init_net`; other clients silently reject non-init namespaces.
  - RDMA_NL_LS is special-cased for backward request/reply semantics and overloading of `NLM_F_ROOT`; behavior differs from conventional netlink dispatch.
- Study notes:
  - `get_cb_table()` is where lazy module loading happens.
  - `rdma_nl_rcv_skb()` deliberately accepts some non-`NLM_F_REQUEST` messages for LS; that exception is central to understanding the receive loop.
