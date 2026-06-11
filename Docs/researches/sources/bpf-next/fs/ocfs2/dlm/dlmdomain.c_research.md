# Research: sources/bpf-next/fs/ocfs2/dlm/dlmdomain.c

Source group: `group-003641-b2288311bf4f`
Grouped report: `Docs/researches/groups/group-003641-b2288311bf4f_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmdomain.c`
- Purpose: lifecycle management for DLM domains: allocate/join/register, protocol negotiation, network handler registration, leave/shutdown, and cluster membership validation.
- Important symbols:
  - Global domain registry: `dlm_domain_lock`, `dlm_domains`, `dlm_domain_events`.
  - Protocol/versioning: static `dlm_protocol = {1,3}`, `dlm_protocol_compare()`, `dlm_query_join_proto_check()`, join wire-packet encode/decode helpers.
  - Lockres/domain lookup and storage: `__dlm_insert_lockres()`, `__dlm_unhash_lockres()`, `__dlm_lookup_lockres[_full]()`, `dlm_lookup_lockres()`, `__dlm_lookup_domain[_full]()`.
  - Join path: `dlm_register_domain()`, `dlm_alloc_ctxt()`, `dlm_join_domain()`, `dlm_try_to_join_domain()`, `dlm_request_join()`, `dlm_send_join_asserts()`, region/nodeinfo validation helpers.
  - Leave path: `dlm_unregister_domain()`, `dlm_begin_exit_domain()`, `dlm_migrate_all_locks()`, `dlm_mark_domain_leaving()`, `dlm_leave_domain()`, `dlm_complete_dlm_shutdown()`.
  - Handler registration: `dlm_register_domain_handlers()` for per-domain DLM traffic, `dlm_register_net_handlers()` for global join/query traffic, plus `module_init`/`module_exit`.
  - Eviction callbacks: `dlm_setup_eviction_cb()`, `dlm_register_eviction_cb()`, `dlm_unregister_eviction_cb()`, `dlm_fire_domain_eviction_callbacks()`.
- Dependencies/configuration:
  - Strongly coupled to `o2hb` heartbeat, `o2net` transport, node manager APIs, recovery threads, worker queues, and debugfs hooks.
  - Build-time module entrypoints initialize slab caches and global handlers.
- Integration role: this is the top-level coordinator for cluster membership and per-domain runtime. Other DLM files assume a joined `dlm_ctxt`, valid protocol negotiation, registered message handlers, and initialized worker/recovery threads.
- Risks:
  - Join/leave is retry-heavy and distributed; races with node death, recovery, and concurrent joins are handled via backoff and state bits, but the code path is complex.
  - Lock ordering is explicitly documented and critical.
  - Compatibility checks are asymmetric by design: major mismatch or requester-minor older than existing is rejected; negotiated minors are reduced to the smallest compatible version.
  - Shutdown depends on migrating all lock resources out before fully leaving; failures can stall on repeated `-EAGAIN`.
- Study notes:
  - The join handshake has three validation layers visible here: live-node agreement, protocol agreement, and optional heartbeat-region/nodeinfo agreement for protocol >= 1.1.
  - `DLM_CTXT_NEW`, `JOINED`, `IN_SHUTDOWN`, and `LEAVING` are the key domain-state transitions surfaced in this file.
