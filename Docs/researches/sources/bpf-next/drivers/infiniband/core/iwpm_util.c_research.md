# Research: sources/bpf-next/drivers/infiniband/core/iwpm_util.c

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/iwpm_util.c`
- Purpose: storage and helper layer for iWARP port-mapper integration: request tracking, map/remap hash tables, remote-info cache, netlink encode/parse utilities, and bulk mapinfo replay to userspace.
- Important symbols/configuration: global request list `iwpm_nlmsg_req_list`; hash tables `iwpm_hash_bucket` and `iwpm_reminfo_bucket`; registration state `iwpm_admin`; helpers `iwpm_create_mapinfo()`, `iwpm_remove_mapinfo()`, `iwpm_add_remote_info()`, `iwpm_get_remote_info()`, `iwpm_get_nlmsg_request()`, `iwpm_wait_complete_req()`, `iwpm_send_mapinfo()`, `iwpm_send_hello()`.
- Dependencies: jhash, netlink parsing helpers, RDMA netlink send routines, spinlocks, semaphores, hash lists.
- Integration role: shared utility backend for `iwpm_msg.c` and `iwcm.c`; it persists mappings long enough to sync a restarted userspace daemon and matches async replies back to waiting callers.
- Risks: global singleton design means no namespace isolation. Hash tables are only protected by coarse spinlocks. `iwpm_wait_complete_req()` converts timeouts to `-EINVAL`, which loses error specificity. Replay path in `iwpm_send_mapinfo()` is complex and split across multiple SKBs.
- Study notes: mapinfo is keyed by local+mapped address pairs; remote-info is keyed by mapped local+mapped remote pairs. Requests use refcounted list nodes plus a semaphore to bridge async netlink callbacks to synchronous callers.
