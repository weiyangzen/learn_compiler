# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp.c

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp.c`
- Purpose: implements the QED NVMe/TCP offload control plane: PF start/stop, connection allocation/release, connection ramrods, async event dispatch, and export of the `qed_nvmetcp_ops` table.
- Important symbols: async callback bridge `qed_nvmetcp_async_event()`, function ramrods `qed_sp_nvmetcp_func_start()/stop()`, per-connection ramrods `qed_sp_nvmetcp_conn_offload()/update()/terminate()/clear_sq()`, pool management `qed_nvmetcp_allocate_connection()/acquire_connection()/release_connection()`, and public ops table `qed_nvmetcp_ops_pass`.
- Dependencies: uses SPQ/ramrod infrastructure, context manager CID allocation, `qed_chain` PBL-backed queues (`r2tq`, `xhq`, `uhq`), LL2 queue resources, IGU SB lookup, firmware HSI structs, and device-wide `cdev->connections` hash.
- Integration role: this is the protocol-specific backend behind `linux/qed/qed_nvmetcp_if.h`. Upper layers get opaque handles, FW CIDs, doorbell addresses, task memory metadata, and helper initializers for NVMe/TCP task contexts.
- Risks: hashed connection lookup/manipulation is not visibly synchronized here, so correctness depends on external serialization. `qed_nvmetcp_stop()` refuses to stop if `cdev->connections` is non-empty, making leaked handles a hard shutdown blocker. Resource cleanup is asymmetric by design: acquired connections are recycled on a free list, while dynamically allocated queue chains are only fully freed from the free list during module teardown.
- Study notes: offload setup programs both TCP and NVMe/TCP-specific fields, including queue PBLs, MAC/IP addressing, keepalive, CQ routing, and `cccid/itid` table metadata. Personality gating happens at a higher layer; this file assumes NVMe/TCP is already selected and enabled.
