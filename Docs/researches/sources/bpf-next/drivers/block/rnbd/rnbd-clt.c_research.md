# Research: sources/bpf-next/drivers/block/rnbd/rnbd-clt.c

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-clt.c`
Purpose: RNBD client block driver proper. It manages RTRS sessions, maps remote block devices into local `gendisk`s, translates block requests into RNBD protocol messages, and handles reconnect/remap/unmap flows.

Important symbols/configuration:
- Global state: `rnbd_client_major`, `index_ida`, `sess_list`, `sess_lock`, `rnbd_clt_wq`.
- Refcount helpers: `rnbd_clt_get/put_sess`, `rnbd_clt_get/put_dev`.
- Session queue-throttling/restart logic: `rnbd_get_permit`, `rnbd_put_permit`, `rnbd_clt_dev_add_to_requeue`, `rnbd_rerun_if_needed`, `rnbd_rerun_all_if_idle`.
- Message paths: `send_msg_open`, `send_msg_close`, `send_msg_sess_info`, `send_usr_msg`, and completions `msg_*_conf`.
- Session lifecycle: `find_and_get_or_create_sess()`, `rtrs_clt_open/query`, reconnect callback `rnbd_clt_link_ev()`.
- Block layer hooks: `rnbd_queue_rq`, `rnbd_softirq_done_fn`, `rnbd_rdma_poll`, `rnbd_rdma_map_queues`, `rnbd_client_ops`.

Dependencies:
- Block multiqueue (`blk-mq`), `gendisk`, queue limits, tag sets.
- RTRS client APIs for transport, permits, requests, reconnect events, and polling.
- Protocol structs/flags from `rnbd-proto.h`.
- Sysfs layer from `rnbd-clt-sysfs.c`.

Integration role:
- Central glue between sysfs-triggered map/unmap control and fast-path block I/O.
- Owns session sharing rules: devices can share a session unless polling mode (`nr_poll_queues`) requires isolation.
- Populates local disk properties from server `OPEN_RSP` limits/capabilities.

Risks:
- Concurrency is complex: session death, reconnect, async admin messages, sysfs unmap, and block I/O all interact through refcounts, list locks, and state transitions.
- Polling-mode compatibility is enforced only at session creation/reuse time; mismatched polling configuration returns `-EINVAL`.
- `exists_devpath()` deduplicates by pathname within a session namespace, which is simple but may surprise if remote naming aliases exist.
- Failure paths are subtle: several operations deliberately drop/retain extra refs because admin message completion and request submission complete independently.
- Queue rerun fairness logic relies on memory barriers around `busy` and queue-bit updates.

Study notes:
- `RNBD_PART_BITS` reserves 64 minors per device, giving 63 partitions plus whole-disk node.
- `rnbd_client_setup_device()` sets queue discard/write-zeroes/cache/FUA features directly from server response; this is where server ABI materially shapes local block behavior.
- `process_msg_open_rsp()` is also used on reconnect; `DEV_STATE_MAPPED_DISCONNECTED` transitions back to `MAPPED` and emits `KOBJ_ONLINE`.
- Module exit first destroys sysfs control files, then closes RTRS, then unmaps devices in parallel workqueue jobs to avoid very slow serial `del_gendisk()` teardown.
