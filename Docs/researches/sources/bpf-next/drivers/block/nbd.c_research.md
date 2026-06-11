# Research: sources/bpf-next/drivers/block/nbd.c

Source group: `group-001066-bb99fcfbb4a4`
Grouped report: `Docs/researches/groups/group-001066-bb99fcfbb4a4_research.md`

## `sources/bpf-next/drivers/block/nbd.c`
- Purpose: network block device core driver, exporting block devices backed by TCP or Unix stream sockets, with both legacy ioctl control and generic-netlink control paths.
- Important symbols/configuration: `nbd_device` owns disk/tagset/config/workqueues; `nbd_config` carries connection array, geometry, flags, debugfs state, and reconnect policy; `nbd_sock` tracks one transport plus transmit serialization and partial-send recovery; `nbd_cmd` stores per-request state (`INFLIGHT`, `REQUEUED`, `PARTIAL_SEND`, cookie, retry count).
- Dependencies: blk-mq, sockets, kernel send/recv APIs, generic netlink (`nbd_genl_family`), debugfs, device sysfs attrs (`pid`, `backend`), and protocol structs/flags from `linux/nbd.h` and `linux/nbd-netlink.h`.
- Integration role: request path is `nbd_queue_rq() -> nbd_handle_cmd() -> nbd_send_cmd()`; receive path is per-socket `recv_work()` reading `struct nbd_reply`, locating the request by unique tag+cookie, optionally reading payload, then completing the blk request. Control plane is split between ioctls (`NBD_SET_SOCK`, `NBD_DO_IT`, etc.) and netlink (`CONNECT`, `DISCONNECT`, `RECONFIGURE`, `STATUS`).
- Behavior highlights: supports multi-connection devices, fallback to surviving sockets, reconnect of dead sockets, optional disconnect-on-close, destroy-on-disconnect, backend identifier matching, and runtime queue-limit updates from server flags such as trim/flush/FUA/write-zeroes.
- Risks: correctness depends on careful interaction between request timeouts, partial sends, reply cookies, socket replacement, and refcounted config lifetime; many paths intentionally return `BLK_STS_OK` after requeueing or scheduling pending work to avoid tag/protocol mismatches; teardown is deliberately asynchronous in places (`nbd_del_wq`) to avoid deadlocks.
- Study notes: read it in three slices: device/config lifetime (`nbd_dev_add`, `nbd_open`, `nbd_config_put`), transmit/timeout/requeue mechanics (`nbd_send_cmd`, `nbd_xmit_timeout`, `nbd_pending_cmd_work`), then netlink orchestration (`nbd_genl_connect`/`disconnect`/`reconfigure`). The cookie+tag handle scheme is central to reply validation.
