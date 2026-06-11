# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_main.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_main.c`
- Purpose: primary IPoIB netdev driver glue: module init/exit, IB client registration, netdev ops, neighbor/path caches, transmit path, sysfs attributes, child interface management hooks, and device allocation/init/uninit.
- Important symbols/configuration: module params `ipoib_sendq_size`, `ipoib_recvq_size`, optional `ipoib_debug_level`; main netdev ops tables for PF/VF and lower-level default ops; global workqueue `ipoib_workqueue`; sysfs attributes `pkey`, `umcast`, `create_child`, `delete_child`, overloaded `dev_id`.
- Integration role: orchestrates everything. It allocates `ipoib_dev_priv`, initializes RDMA netdev integration, routes unicast/multicast TX through neighbor/path logic, manages parent/child interfaces, and registers one netdev per IB port via `ib_client`.
- Dependencies: heavy use of Linux netdevice core, rtnl and upper/lower device APIs, address resolution helpers, SA client registration, and all other local IPoIB modules.
- Risks: this file carries most lifetime/locking complexity. Neighbor hash uses RCU plus explicit refcounts and delayed GC; path records combine RB tree membership, async SA queries, AH replacement, and queued SKBs. Mode switching (`ipoib_set_mode`) intentionally drops and reacquires RTNL in a nontrivial way; child interface registration/unregistration also has delicate error flows.
