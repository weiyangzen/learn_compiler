# Research: sources/bpf-next/drivers/crypto/virtio/virtio_crypto_mgr.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/virtio/virtio_crypto_mgr.c`
Maintains the global list of virtio-crypto devices, reference/module counts, NUMA-aware device selection, capability filtering, and service start/stop registration for skcipher and akcipher. The important symbols are `virtcrypto_devmgr_add_dev()`, `virtcrypto_get_dev_node()`, `virtcrypto_dev_start()`, `virtcrypto_dev_stop()`, and `virtcrypto_algo_is_supported()`, which turn device config bitmaps into runtime algorithm availability. Two visible risks: `virtcrypto_dev_get()` increments `ref_count` before `try_module_get()` and does not roll back on failure, and device selection/ref acquisition happens outside the manager lock, leaving a small lifetime/race window to audit.
