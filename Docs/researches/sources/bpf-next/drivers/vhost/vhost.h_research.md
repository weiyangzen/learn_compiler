# Research: sources/bpf-next/drivers/vhost/vhost.h

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/vhost/vhost.h`
- Internal vhost core header: defines the worker/workqueue model (`vhost_work`, `vhost_worker`, `vhost_poll`), virtqueue/device state (`vhost_virtqueue`, `vhost_dev`), message/logging structures, feature helpers, and the function surface used by concrete transports like `vhost-vsock`.
- Important symbols/config: `VHOST_FEATURES`, `VHOST_FEATURES_U64()` and endianness helpers gate virtio feature negotiation; `vhost_vq_set_backend()/get_backend()` attach transport-private state; `vq_err()` both logs and signals `error_ctx`; worker selection is abstracted by `vhost_worker_ops` and `fork_owner/use_worker`.
- Integration/risk/study notes: tightly coupled to Linux eventfd, poll, mm, iotlb, irq-bypass, and virtio ring ABI; concurrency is central (`mutex`, RCU `worker`, spinlock-protected IOTLB, async work lists); study queue lifecycle from `vhost_dev_init()` through `vhost_get_vq_desc()`, `vhost_add_used*()`, notification helpers, and ownership/reset paths.
