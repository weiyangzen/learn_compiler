# Research: sources/bpf-next/include/uapi/linux/virtio_fs.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_fs.h`
- Purpose: virtio-fs configuration ABI.
- Important symbols: packed `virtio_fs_config` containing fixed-size UTF-8 `tag[36]` and `num_request_queues`; shared-memory capability ID `VIRTIO_FS_SHMCAP_ID_CACHE`.
- Dependencies/integration: depends on standard virtio headers; ties into virtio PCI shared-memory capability naming through the cache SHM ID comment.
- Risks/study notes: `tag` is NUL-padded but not conceptually a C string of arbitrary length; queue count is config-space negotiated and should gate request-queue setup.
