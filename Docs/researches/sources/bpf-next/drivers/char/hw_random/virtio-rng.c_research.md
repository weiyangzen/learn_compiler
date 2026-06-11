# Research: sources/bpf-next/drivers/char/hw_random/virtio-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/virtio-rng.c`
Virtio entropy consumer that keeps one input buffer permanently queued on a single virtqueue, wakes readers when the host fills it, and requeues immediately after the local cache is consumed. Important symbols are `virtrng_info`, `random_recv_done()`, `request_entropy()`, and the split between probe/scan and freeze/restore, which delays `hwrng_register()` until after virtio core scanning. Risks/study notes: `virtqueue_add_inbuf()` return value is ignored, and concurrency relies on completion ordering plus `data_avail` release/acquire semantics rather than explicit locking.
