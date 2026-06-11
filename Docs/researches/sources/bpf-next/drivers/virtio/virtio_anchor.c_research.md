# Research: sources/bpf-next/drivers/virtio/virtio_anchor.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virtio/virtio_anchor.c`
- Purpose: small policy/indirection unit for restricted-memory-access handling in virtio.
- Important symbols: `virtio_require_restricted_mem_acc`, `virtio_check_mem_acc_cb`.
- Dependencies: consumed by `virtio.c` during `virtio_features_ok()`.
- Integration role: exports a default callback pointer that other code can override, allowing platform-wide policy on whether `VIRTIO_F_VERSION_1` and `VIRTIO_F_ACCESS_PLATFORM` are mandatory.
- Risks: global function pointer policy is simple but process-wide; incorrect override affects all virtio devices.
- Study notes: default behavior is permissive (`virtio_no_restricted_mem_acc` returns false); `virtio_require_restricted_mem_acc()` is a helper that always returns true for use as a replacement callback.
