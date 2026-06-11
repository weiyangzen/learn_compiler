# Research: sources/bpf-next/drivers/net/xen-netfront.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/net/xen-netfront.c`
- Purpose: Xen virtual NIC frontend driver. It owns frontend queue/ring setup, grant management, NAPI RX/TX completion, Xenbus negotiation/reconnect, feature fixing, XDP support, and multi-queue operation.
- Important symbols/config: module params `xennet_max_queues` and `trusted`; queue state in `struct netfront_queue`; setup paths `talk_to_netback()`, `setup_netfront_*()`, `xennet_create_queues()`; fast paths `xennet_start_xmit()`, `xennet_poll()`, `xennet_tx_buf_gc()`; XDP hooks `xennet_xdp_set()`, `xennet_xdp_xmit()`, `xennet_run_xdp()`.
- Integration/risk/study notes: this is the peer of the netback files above. It negotiates feature flags via XenStore, shares grant-backed TX/RX rings, and optionally bounces TX data to zeroed pages when the backend is untrusted to avoid data leakage. Risks cluster around ring accounting, reconnect teardown, and XDP reconfiguration waits on backend state; the driver also relies on backend correctness for response counts and slot continuation semantics.
