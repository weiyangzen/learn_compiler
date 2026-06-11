# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_main.c

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_main.c`
- Purpose: wraps the generic RDMA/IPoIB netdevice with HFI1-specific lifecycle, multicast, queue, and private-state setup.
- Important symbols:
  - `qpn_from_mac()` derives the QPN from bytes 1..3 of `dev_addr`; this mapping is central to device lookup and multicast attachment.
  - `hfi1_ipoib_dev_init()/uninit()` delegate to original `netdev_ops`, then register/unregister the netdev in HFI1’s `dev_tbl` via `hfi1_netdev_add_data()/remove_data()`.
  - `hfi1_ipoib_dev_open()/stop()` acquire/release the `rvt_qp`, enable/disable shared RX queues and TX NAPI, and guard against missing QP with `-EINVAL`.
  - `hfi1_ipoib_setup_rn()` fills `struct rdma_netdev` hooks (`send`, `tx_timeout`, multicast attach/detach, `set_id`), initializes TX/RX resources, and replaces `netdev->netdev_ops` with HFI1 wrappers.
  - `hfi1_ipoib_rn_get_params()` gates support on `RDMA_NETDEV_IPOIB`, AIP capability, available netdev contexts, and valid `port_num`.
- Dependencies: relies on `ipoib.h`, `hfi.h`, the `rvt_*` QP lookup/refcount APIs, `ib_query_pkey()`, and netdev RX/TX helpers implemented in the adjacent files.
- Integration role: entry point that binds RDMA netdev allocation to HFI1 queueing/resource management; the rest of IPoIB TX/RX logic assumes this setup populated `priv`, `priv->qp`, `priv->txqs`, and shared RX state.
- Risks:
  - QPN is encoded from MAC bytes; any mismatch with upstream MAC/QPN conventions breaks device-table lookup and multicast association.
  - `hfi1_ipoib_dev_stop()` returns early if `priv->qp` is already NULL, so underlying `ndo_stop()` is skipped in that path.
  - Open/stop sequencing depends on refcounting and RCU correctness around `rvt_lookup_qpn()`.
- Study notes: trace initialization order: original ndo init/open first, HFI1 registration second; teardown is the reverse. The multicast helpers repeat QPN lookup instead of using `priv->qp`, so attach/detach work even outside the open path if lookup succeeds.
