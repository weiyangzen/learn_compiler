# Research: sources/bpf-next/drivers/crypto/virtio/virtio_crypto_core.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/virtio/virtio_crypto_core.c`
Owns virtio device bring-up/teardown: request cleanup, control/data virtqueue callbacks, workqueue completion handling, virtqueue discovery, per-data-queue `crypto_engine` allocation, config-status updates, probe/remove, and PM freeze/restore. Integration flows from virtio config-space capability reads to `virtcrypto_dev_start()` in the manager, then to per-algorithm registration once the device advertises `VIRTIO_CRYPTO_S_HW_READY`. Important risks are visible in the synchronous control path with no completion timeout, and in `virtcrypto_find_vqs()` error handling where previously allocated per-queue engines are not explicitly torn down if a later queue allocation fails.
