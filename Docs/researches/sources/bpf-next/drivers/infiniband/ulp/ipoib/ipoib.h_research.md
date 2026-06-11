# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib.h

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib.h`
- Purpose: central ABI/internal header for IPoIB; defines wire/header sizes, queue limits, flag bits, main private structs, and function contracts shared across datapath, multicast, CM, netlink, and VLAN code.
- Important symbols/configuration: `IPOIB_ENCAP_LEN`, `IPOIB_PSEUDO_LEN`, `IPOIB_CM_MTU`, ring sizes, flush levels, neighbor/multicast/path limits, and many `IPOIB_FLAG_*` bits drive device lifecycle. `IPOIB_OP_RECV` and conditional `IPOIB_OP_CM` are embedded in work request IDs to demux CQ completions.
- Core data structures: `ipoib_dev_priv` owns netdev state, QPs/CQs/PD, work items, path/multicast trees, neighbor hash, and optional CM state. `ipoib_path`, `ipoib_neigh`, `ipoib_mcast`, `ipoib_ah`, `ipoib_cm_{tx,rx,dev_priv}` model path resolution, neighbor caching, multicast joins, AH lifetime, and connected-mode endpoints.
- Dependencies/integration: tightly coupled to Linux netdev/NAPI/SKB APIs and RDMA verbs/SA/CM APIs. Inline helpers like `ipoib_priv()`, `skb_add_pseudo_hdr()`, `ipoib_build_sge()`, and CM feature stubs hide backend differences from callers.
- Risks/study notes: many structures are shared under mixed locking (`tx_lock`, `priv->lock`, RCU, mutexes, completions), so lifetime rules matter more than field meaning. The `#ifdef CONFIG_INFINIBAND_IPOIB_CM/DEBUG` blocks materially change behavior and available helpers; read this header first before following any `.c` file.
