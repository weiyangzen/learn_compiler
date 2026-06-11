# Research: sources/bpf-next/fs/fuse/virtio_fs.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/fuse/virtio_fs.c`
- Purpose: implements the virtio-fs transport, mount plumbing, sysfs exposure, virtqueue management, DAX window setup, and request/forget submission/completion for FUSE over virtio.
- Important symbols/config: `struct virtio_fs`, `struct virtio_fs_vq`, `virtio_fs_probe/remove`, `virtio_fs_get_tree`, `virtio_fs_fill_super`, `virtio_fs_enqueue_req`, `virtio_fs_send_req`, `virtio_fs_send_forget`, `virtio_fs_setup_vqs`, `virtio_fs_setup_dax`; config-sensitive paths include `CONFIG_FUSE_DAX` and `CONFIG_PM_SLEEP`; mount option parsing supports `dax={always,never,inode}`.
- Dependencies/integration: ties together `virtio`, `fuse_conn_init`, `fuse_dev_install`, `virtqueue_*`, per-queue workqueues, sysfs/kobject APIs, DAX (`alloc_dax`, `devm_memremap_pages`), and VFS `fs_context` mount flow. `virtio_fs_fiq_ops` is the transport-specific `fuse_iqueue_ops`.
- Risks: queue lifecycle is subtle: request lists, `in_flight` accounting, teardown ordering, and retry-on-`-ENOSPC` all must align. Response validation (`len`, `unique`) is explicit protocol hardening. Mount/remove races are serialized via `virtio_fs_mutex`.
- Study notes: the transport uses a bounce buffer (`req->argbuf`) for non-page args because stack-backed args cannot be DMA-mapped directly. `fc->max_pages_limit` is reduced by `FUSE_HEADER_OVERHEAD` to fit virtqueue scatter-gather capacity.
