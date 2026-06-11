# Research: sources/bpf-next/drivers/xen/gntalloc.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/gntalloc.c`
Purpose: `/dev/xen/gntalloc` userspace allocator for grant references backed by kernel pages, including mmap exposure and optional unmap notifications.

Important symbols/configuration:
- `struct gntalloc_gref` is the per-grant object: page, file-local offset, user count, grant ref id, unmap notification config.
- Global `limit` module param caps total outstanding allocations.
- `add_grefs()` allocates pages, grants foreign access, and attaches entries both globally and to the file.
- `gntalloc_ioctl_unmap_notify()` configures clear-byte and/or event-channel notifications for teardown.

Dependencies:
- Grant-table API: `gnttab_grant_foreign_access`, `gnttab_end_foreign_access`, `gnttab_free_grant_reference`.
- Event-channel refcount helpers `evtchn_get/put`.
- Linux miscdevice, mmap/vma ops, and page insertion.

Integration role:
- Producer side of Xen grant sharing for userspace: create sharable pages locally, hand grant refs to a peer, then map them locally with `mmap`.
- Complements `/dev/xen/gntdev`, which consumes foreign grants.

Risks:
- Global `gref_list` and `gref_size` enforce quota, but grants can remain pinned by remote domains after local users disappear; cleanup is deferred to later operations.
- Unmap notifications must manage event-channel references carefully; the code explicitly acquires the new ref before dropping the old one.
- `find_grefs()` assumes contiguous `file_index` layout within the file’s list.

Study notes:
- Important lifecycle split: allocation/grant creation happens in ioctl, local access happens later in `mmap`.
- `users` counts both file ownership and VMA mappings; releasing a file does not necessarily free the underlying grant immediately.
